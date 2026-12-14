# 🛡️ SafeScan QR — Zero-Trust Payload Sandbox

**SafeScan QR** is a 100% client-side, offline-capable Progressive Web App (PWA) that intercepts QR codes, web links, and UPI/BharatQR payment payloads inside an isolated virtual sandbox **before** they reach your mobile browser or payment app.

Built to defend against **Quishing (QR Phishing)**, **UPI Sticker-Swap Fraud**, **Malvertising Redirect Chains**, and **Invalid TLS/SSL Traps** with zero backend latency and complete user privacy.

---

## 🚨 The Problem
Native smartphone cameras execute QR payloads blindly—immediately opening a browser or launching a UPI payment intent before the user can inspect what is embedded inside. Attackers exploit this gap through:
* **UPI Sticker-Swap Scams:** Pasting a personal P2P QR code over a legitimate merchant standee while spoofing the display name (`pn`).
* **Quishing & KYC Traps:** Embedding unencrypted `http://` or high-abuse TLD (`.xyz`, `.click`, `.top`) bank impersonation links inside public QR codes.
* **Drive-By APK Trojans & Malvertising:** Triggering automatic `.apk` downloads or multi-hop ad-network tracking redirects behind untrusted TLS certificates.

---

## 🏗️ 4-Layer Technical Architecture

### 1. 4-Pass Computer Vision & Hardware Decoding Pipeline
* Combines `html5-qrcode` with the browser’s native hardware-accelerated **`BarcodeDetector` API** at 15 FPS / 1280px resolution without cropping quiet zones.
* Includes an off-screen **HTML5 `<canvas>` luminance-thresholding & color-inversion pipeline** ($0.299R + 0.587G + 0.114B$) to reliably decode colored UPI standees (e.g., PhonePe) and dark-mode/inverted QRs (e.g., FamPay).

### 2. Multi-Standard Payload & Financial Parser
* **NPCI `upi://pay` URI Dissection:** Extracts `pa` (VPA), `pn` (Payee Name), `am` (Locked Amount), `mc` (Merchant Category Code), `orgid`, `sign` (NPCI digital signature), and `aid` (Google Pay NPCI App ID).
* **EMVCo / BharatQR TLV Parser:** Iteratively parses ISO/IEC 18004 Tag-Length-Value strings (`000201...`) to extract Merchant Account Info (Tags `26`/`27`), MCC (Tag `52`), Transaction Amount (Tag `54`), and Merchant Name (Tag `59`).
* **PSP Deep-Link Wrapper Recognition:** Detects hosted payment wrappers (`phon.pe`, `p.paytm.me`, `gpay.app.goo.gl`, `bharatpe.com`, `razorpay.me`).

### 3. Heuristic Threat Engine & Live TLS Certificate Probe
* **Merchant vs. Personal P2P Verification:** Ignores spoofable display names (`pn`) and checks for verified Merchant Category Codes (`mc`), NPCI signatures (`sign`), and official merchant VPA prefixes (`paytmqr`, `bharatpe`, `BCR2DN`, `gpay-`) to flag tampered personal P2P stickers.
* **Web & Malvertising Heuristics:** Detects unencrypted `http://` transport, high-abuse TLDs, social-engineering lure keywords (`kyc`, `verify`, `refund`, `aadhaar`), brand typosquatting, URL shorteners, direct `.apk`/`.exe` payloads, and pop-under ad-network fingerprinting parameters.
* **Live TLS/SSL Handshake Probe (`AbortController`):** Executes a non-blocking, script-isolated `fetch(..., { mode: 'no-cors' })` probe during sandbox detonation to catch invalid, expired, or untrusted SSL certificates (`NET::ERR_CERT_AUTHORITY_INVALID`) in real time.

### 4. Zero-Trust Sandbox & Offline-First PWA
* **Isolated Preview:** Blocks external JavaScript execution and automatic redirects while displaying a sanitized DOM/intent telemetry breakdown and risk score (`0–100`).
* **100% Client-Side Privacy:** No scanned VPAs, transaction amounts, or camera frames ever leave the user's device.
* **Offline Resilience:** Powered by a Network-First **Service Worker (`sw.js`)** and Web App Manifest (`manifest.json`) for native home-screen installation and offline operation.

---

## 📂 Project Structure

```text
safescan-qr/
├── index.html      # UI, 4-pass QR decoder, UPI/EMV parser, TLS probe & sandbox engine
├── sw.js           # Network-first Service Worker for offline PWA caching
├── manifest.json   # PWA manifest for Android/iOS home-screen installation
└── README.md       # Project documentation
