# EJ Fast

A full-featured Progressive Web App (PWA) that works like a native Android app.

---

## 📱 Install on Android Phone

### Method 1 – Using Your Computer (Recommended)

1. **Unzip** this folder on your computer
2. Run a local server inside the folder:
   - **Python** (easiest):  
     `python3 -m http.server 8080`
   - **Node.js**:  
     `npx serve .`
3. Connect phone and PC to the **same WiFi**
4. Find your computer's IP: run `ipconfig` (Windows) or `ifconfig` (Mac/Linux)
5. Open Chrome on your Android phone → go to `http://YOUR_PC_IP:8080`
6. Chrome will show **"Add to Home Screen"** banner → tap **Install**
7. EJ Fast icon appears on your home screen — works like a native app! ✅

### Method 2 – GitHub Pages (Free Hosting, No Computer Needed After Setup)

1. Create a free account at github.com
2. Create a new repository → name it `ejfast`
3. Upload all files from this folder
4. Go to Settings → Pages → Source: `main` branch → Save
5. Open `https://YOUR_USERNAME.github.io/ejfast` on your Android phone
6. Tap **Add to Home Screen** → Install ✅

---

## ✨ Features

| Feature | Description |
|---|---|
| 📔 **Diary** | Daily journal with date grouping |
| 🔬 **Research** | Research notes with tags |
| 👤 **Personal** | Personal notes & info |
| ⏰ **Reminders** | Notifications, repeat options |
| 💰 **Dues** | Track lent/borrowed money |
| 💼 **Office** | Tasks, notes, meetings, ideas |
| 📸 **Gallery** | Camera capture, pick from files |
| ✂️ **Crop Tool** | Canvas-based image cropper |
| 💾 **Export** | Save images as PDF, JPG, PNG |
| 💳 **Card Vault** | Store card photos securely |
| 💬 **WhatsApp** | Quick open chats via deep link |
| 👥 **Multi-user** | Admin adds users by phone |
| 🔑 **OTP Reset** | PIN reset via OTP in profile |
| 📵 **Offline** | Works without internet after install |

---

## 🔐 First Launch

1. You'll see a **setup screen** — create your admin account
2. Enter your name, phone number, and a 4-6 digit PIN
3. You're in! All data stays on your device only.

## 👥 Adding Users

1. Go to **Profile** (top right 👤 icon)
2. Tap **Manage Users** → **Add User**
3. Enter their name and phone number
4. An **OTP code** is generated — share it with them
5. They open the app → Login → **Forgot PIN** → enter their phone + OTP → set new PIN

## 🔑 Forgot PIN?

1. Ask your admin to open their **Profile → Reveal OTP**
2. Go to Login → **Forgot PIN?**
3. Enter your phone, the OTP, and set a new PIN

---

## 📁 Files

```
ejfast/
├── index.html      ← Main app (all features here)
├── manifest.json   ← PWA configuration
├── sw.js           ← Service worker (offline support)
├── icons/
│   ├── icon-192.png
│   └── icon-512.png
└── README.md
```

---

## 💡 Tips

- **Swipe left/right** to switch tabs
- **Pin** important notes so they appear at the top
- Reminders fire notifications even when app is in background (if Chrome is running)
- All data is stored locally on your device in IndexedDB — nothing goes to any server
- To back up data, use Chrome's export feature or bookmark sync

---

*Built with HTML5, CSS3, Vanilla JS — No frameworks, no servers, no tracking.*
