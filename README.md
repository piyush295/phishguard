# 🛡️ PhishGuard — Message Scam Check Karo

**Rack It Up 2026** ke liye banaya gaya project. Email, SMS ya WhatsApp message paste karo — PhishGuard turant **0–100 risk score** aur **Hinglish me wajah** batata hai ki message scam kyun lag raha hai.

## Problem
India me roz lakhon log KYC update, lottery, bijli bill aur OTP wale fake messages se thage jaate hain. Zyada tar tools English me hote hain aur sirf "spam" bol dete hain — wajah nahi samjhate. Aam aadmi ko apni bhasha me, saaf wajah chahiye.

## Solution
Ek single-page web app (HTML/CSS/JavaScript, koi backend nahi, koi data server par nahi jaata):

- **Paste & check** — message daalo, 2 second me result
- **Risk score 0–100** rang ke saath: hara (safe), peela (savdhaan), laal (scam)
- **Hinglish reasons** — har khatra aasan bhasha me samjhaya gaya
- **4 ready examples** — Bank KYC, Lottery, APK scam aur safe message, demo ke liye

## Detection rules
- Shortened links (bit.ly, tinyurl…) aur IP-address links
- Fake brand website (link me SBI/Paytm ka naam, lekin official domain nahi)
- Unknown / suspicious domain (.xyz, .top…) aur http (non-secure) link
- Urgency aur darr wale shabd ("account blocked", "immediately", "power cut")
- OTP / PIN / CVV / password mangna
- KYC/Aadhaar update ka jhansa
- APK ya app download karwana
- Lottery/prize lalach, pehle fee mangna, refund scam
- Sender mismatch, personal mobile number, "kisi ko mat batao"
- Zyada CAPS aur "!" marks

## Kaise chalaye
`index.html` browser me kholo — bas. Internet bhi nahi chahiye, sab kuch phone/laptop par hi chalta hai (privacy safe).

Deploy karne ke liye: GitHub Pages / Netlify / Vercel par `index.html` daal do.

## Tech
HTML, CSS, vanilla JavaScript. Koi library, koi backend, koi API key nahi.

## Aage ka plan
- Hindi/regional language messages ke aur rules
- Screenshot se text padhna (OCR)
- WhatsApp bot / browser extension
- ML model ke saath hybrid scoring

## Team
Piyush Kumar (RAKSHANEX) — cybersecurity professional, Samastipur, Bihar.
