# Slot Snipper

A Chrome extension that helps you book IVAC visa appointments. It watches for open
slots during the booking window, signs you in, uploads your webfiles, guides the
OTP step, and alerts you the moment a slot is found.
CAPTCHA and payment always stay in your hands — the extension never solves
CAPTCHAs and never touches your money.

## Features

- Automatic slot watching during the IVAC booking window (Sun–Thu, Sat)
- Saved-profile sign-in with your webfiles uploaded in order (up to 4 applicants)
- OTP guidance — the code is shown to you, you type and submit it yourself
- Instant sound + popup alerts: slot found, OTP needed, payment ready, and more
- Booking history with your slot and payment status
- Licensed per device — one key, one machine

## Install

1. Download `Slot Snipper.zip` from this repository and unzip it.
2. Open `chrome://extensions` in Chrome and turn on **Developer mode** (top right).
3. Click **Load unpacked** and select the unzipped folder.
4. Click the extension icon — it opens the IVAC sign-in page with the panel ready.

## Activate your license

Open the **Help** tab in the extension, paste your license key, and press
**ACTIVATE**. Paid keys are locked to one device: send your **Device ID**
(shown in the same Help tab) when you buy, so your key is made for your machine.

## Set up OTP forwarding

The extension can show your IVAC OTP code on screen as soon as the SMS arrives,
so you don't have to pick up the phone mid-booking. The code is only *shown* to
you — you still type it in and press submit yourself.

1. On the phone that receives the IVAC SIM's SMS, install a free SMS forwarder
   app that supports webhooks (e.g. **SMS Forwarder** by frzinapps), open it,
   and give it **all the permissions it asks for** — SMS access above all,
   because without it the app cannot read or forward your OTP.
2. In the extension, open the **SETTINGS** tab, press **GENERATE OTP LINK**
   to create your personal OTP link, then copy it.
   Leave the OTP endpoint field exactly as it is (`https://ntfy.sh`).
3. In the forwarder app, add a new **webhook / URL** forwarder and paste the
   OTP link as the address.
4. Set the message filter text to `IVACBD` (sender: any, regex off) — IVAC
   messages start with that word, so only they are forwarded.
5. Keep the forwarder switched on during the booking window.

When IVAC sends the OTP, the code appears in the extension's **RUN** tab.
Type it into the six OTP boxes and press **SUBMIT OTP** — the extension then
passes it to IVAC and continues automatically.

## Updates

In the extension: **Help tab → CHECK FOR UPDATE**. If a newer version is out,
you'll get a download button — unzip it over your old folder, press the reload
icon on `chrome://extensions`, and reload the IVAC tab. Your profiles and
webfiles are kept.

## Support

- Email: sohelrana.mce@gmail.com
- WhatsApp: [Chat on WhatsApp](https://wa.me/8801736655783)

Send your Device ID and Key ID (both shown in the Help tab) so support can find
your license quickly.
