// Firebase Cloud Function (v2) — Deploy when on Firebase Blaze Plan
// Sends automated Email (Nodemailer) + WhatsApp (Twilio) / Viber Bot message
// to BOTH Admin and Vendor whenever a new booking is created in Firestore.

const { onDocumentCreated } = require("firebase-functions/v2/firestore");
const admin = require("firebase-admin");
const nodemailer = require("nodemailer");

admin.initializeApp();
const db = admin.firestore();

exports.notifyOnNewBooking = onDocumentCreated("bookings/{bookingId}", async (event) => {
  const bk = event.data.data();
  if (!bk) return;

  // 1. Load Admin Notification Settings & Vendor Contact Details
  const settingsSnap = await db.collection("settings").doc("notifications").get();
  const settings = settingsSnap.exists ? settingsSnap.data() : {};

  let vendorEmail = "";
  let vendorPhone = "";
  if (bk.vendor) {
    const vQuery = await db.collection("vendors").where("bizName", "==", bk.vendor).limit(1).get();
    if (!vQuery.empty) {
      const vd = vQuery.docs[0].data();
      vendorEmail = vd.alertEmail || vd.email || "";
      vendorPhone = vd.viber || vd.phone || "";
    }
  }

  const subject = `New Booking ${bk.id} — ${bk.title}`;
  const textBody =
    `A new booking has been made on Explore Kaashidhoo!\n\n` +
    `Booking ID: ${bk.id}\n` +
    `Service: ${bk.title}\n` +
    `Vendor: ${bk.vendor}\n` +
    `Customer: ${bk.customer || "Customer"}\n` +
    `Date: ${bk.date}\n` +
    `Amount: ${bk.amountMvr || 0} MVR\n` +
    `Payment Method: ${bk.payMethod}`;

  // 2. Send Email to BOTH Admin and Vendor (configure SMTP_USER & SMTP_PASS in Firebase Secrets)
  const recipients = [settings.adminEmail, vendorEmail].filter(Boolean);
  if (recipients.length && process.env.SMTP_USER && process.env.SMTP_PASS) {
    const transporter = nodemailer.createTransport({
      service: "gmail",
      auth: { user: process.env.SMTP_USER, pass: process.env.SMTP_PASS }
    });
    await transporter.sendMail({
      from: `"Explore Kaashidhoo" <${process.env.SMTP_USER}>`,
      to: recipients.join(", "),
      subject,
      text: textBody
    });
  }

  // 3. Send Automated WhatsApp / Viber Message to BOTH Admin and Vendor
  // Example using Twilio WhatsApp API (set TWILIO_SID, TWILIO_TOKEN, TWILIO_WHATSAPP_FROM in Secrets)
  const phones = [settings.adminPhone, vendorPhone].filter(Boolean);
  if (phones.length && process.env.TWILIO_SID && process.env.TWILIO_TOKEN) {
    const auth = Buffer.from(`${process.env.TWILIO_SID}:${process.env.TWILIO_TOKEN}`).toString("base64");
    for (const phone of phones) {
      const cleanPhone = phone.replace(/\s+/g, "");
      await fetch(`https://api.twilio.com/2010-04-01/Accounts/${process.env.TWILIO_SID}/Messages.json`, {
        method: "POST",
        headers: {
          Authorization: `Basic ${auth}`,
          "Content-Type": "application/x-www-form-urlencoded"
        },
        body: new URLSearchParams({
          From: process.env.TWILIO_WHATSAPP_FROM || "whatsapp:+14155238886",
          To: `whatsapp:${cleanPhone}`,
          Body: textBody
        })
      });
    }
  }
});
