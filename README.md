# Receiptile POC — Powered by Involink

A browser-based simulation of the Receiptile experience — tap an NFC tile, receive a digital receipt instantly on your phone. No app required.

Built as a Phase 1 proof-of-concept for the Receiptile hardware prototype using Involink branding.

---

## Live Demo

**[https://yourusername.github.io/receiptile-poc](https://yourusername.github.io/receiptile-poc)**

> Replace `yourusername` with your GitHub username after deploying.

---

## What it simulates

```
POS Terminal  →  NFC Tile (NTAG216)  →  Customer Phone
     ↓                  ↓                      ↓
 ESC/POS print    PN532 writes URL       Receipt opens
 Sewoo SLK-T323EB  Ed25519 signed        in browser
```

1. Select a sample receipt (or enter custom text)
2. Watch the Sewoo SLK-T323EB print simulation
3. PN532 module encodes the URL into the NTAG216 sticker
4. Click **TAP PHONE** — receipt opens on the phone screen
5. Export to PDF, Apple Wallet, or Xero

---

## Deploy to GitHub Pages — 5 Steps

### Step 1 — Create a new GitHub repository

Go to [github.com/new](https://github.com/new) and create a repo named `receiptile-poc`.  
Set it to **Public** (required for free GitHub Pages).

### Step 2 — Clone the repo locally

```bash
git clone https://github.com/yourusername/receiptile-poc.git
cd receiptile-poc
```

### Step 3 — Add the files

Copy `index.html` and `README.md` into the cloned folder, then:

```bash
git add index.html README.md
git commit -m "Initial POC simulation"
git push origin main
```

### Step 4 — Enable GitHub Pages

1. Go to your repo on GitHub
2. Click **Settings** → **Pages** (left sidebar)
3. Under **Source**, select **Deploy from a branch**
4. Branch: `main` · Folder: `/ (root)`
5. Click **Save**

### Step 5 — Access your live URL

GitHub will show your URL within ~60 seconds:

```
https://yourusername.github.io/receiptile-poc
```

---

## Hardware (Real POC)

| Item | Model | Status |
|---|---|---|
| Thermal Printer | Sewoo SLK-T323EB | Have (Facebook Marketplace) |
| NFC Tags | NTAG216 stickers ×10 | Buy — Mikroelectron, Amman |
| NFC Writer | PN532 module | Buy — Mikroelectron (call first) |
| USB Cable | USB-A to USB-B | If not bundled |

**Mikroelectron:** Queen Rania St, Khalifa Building, 3rd Floor, Amman · +962 795 909 648

---

## Tech Stack (Simulation)

- Pure HTML + CSS + Vanilla JS — zero dependencies
- Tabler Icons via CDN
- Poppins + Almarai fonts via Google Fonts
- Involink brand palette (#007070 teal · #3ECAB0 turquoise)

## Tech Stack (Real Backend — Phase 2)

```bash
pip install fastapi uvicorn python-escpos nfcpy ndeflib sqlalchemy pynacl "qrcode[pil]" pdfplumber jinja2 python-multipart pillow
```

---

## Brand

Built with [Involink](https://involink.io) brand identity — teal `#007070`, turquoise `#3ECAB0`, Poppins / Almarai typefaces.

---

*Mohammad Sayfe · JoPACC · May 2026*
