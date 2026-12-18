# PenSync — Turn Your Android Tablet into a Pro Windows Drawing Tablet

![PenSync Poster](PenSync_Poster.jpg)

PenSync transforms your Android tablet with an active stylus (Moto Pad 60 Pro, Samsung Galaxy Tab S-series, etc.) into a high-precision, ultra-low-latency Windows drawing tablet — **completely free, driverless, and secure**.

**Creator & Architect:** Ankit Raj  
**Contact & Support:** ar443203@gmail.com  

---

## ✨ What's New & Improved

- **Light Glass UI & Responsive Dashboard:** Fully redesigned Windows control panel with a clean porcelain & sky-blue Light Glass theme, 280 px navigation sidebar, creator & connection status cards, and a responsive two-column dashboard featuring a large live-pen tracking canvas and pressure bar.
- **Refined Android & Radial Menu Experience:** Matching Light Glass palette across the tablet app (`MainActivity` & `TabletActivity`), refreshed `RadialMenuWindow` with high-contrast hover states, and smoother touch/stylus controls.
- **Hardware Palm Rejection + Simultaneous Touch:** Automatically rejects resting single-finger palm contact while your stylus is active or hovering, while still letting you use multi-finger gestures to pan and zoom without interrupting your brush stroke.
- **True Driverless Mode (Zero Reboot):** Runs natively in user-space via Windows Synthetic Pointer Injection (`PT_PEN`), eliminating kernel driver headaches, test-signing watermarks, and multi-monitor scaling issues.
- **Context-Aware App Profiles & Dynamic Pie Menu:** Automatically detects the active Windows app under your cursor (Photoshop, Lightroom, Lightroom Classic, Krita, Blender, Clip Studio Paint, Corel Painter, ZBrush, Illustrator, and more) and updates your tablet's Express Keys and Radial Dial shortcuts in real time.
- **Pure Trackpad Mode & Left/Right-Hand Toggle:** Deselect mouse buttons on the tablet to use it as a responsive multi-touch trackpad, or flip the Express Key sidebar between left- and right-handed layouts on the fly.
- **Reliable USB Auto-Connect & Pairing:** Improved ADB tunnel handling and local storage permissions so plugging in over USB automatically launches the tablet app and reconnects seamlessly.

---

## 🚀 Upcoming Features (Coming Soon!)

We are actively building the next major evolution of PenSync — **PenSync Display**:

- **Zero-Latency Screen Mirroring:** Stream your Windows desktop straight to your tablet over USB at high refresh rates with imperceptible lag.
- **1:1 Display Accuracy:** Pixel-accurate nib-to-cursor alignment with distortion-free aspect fitting so every stroke lands exactly where your pen touches the glass.
- **Pro Editing Integration:** Built specifically for photo retouching and digital art workflows (Lightroom masking, Photoshop brushes, live tool cursor sync, and simultaneous multi-touch canvas navigation).

*Stay tuned — PenSync Display is coming soon!*

---

## 🔐 Core Architecture & Security

- **8192-Level Pressure, Tilt & Eraser:** Unbuffered Android stylus dispatch captures full pressure curves, X/Y tilt, barrel button, and eraser state.
- **Encrypted & Mutually Authenticated (Protocol v2):** Every USB and Wi-Fi session uses ECDSA P-256 identity keys, a 6-digit SAS pairing confirmation on both screens, and AES-256-GCM encrypted packets.
- **Hybrid USB + Wi-Fi Transport:** Rock-solid `adb reverse` over USB, or Private-subnet encrypted UDP with packet redundancy for wireless drawing.

---

## 📦 How to Install & Connect

### 1. Windows Installation
1. Download and run **`PenSync_Setup.exe`** from this repository.
2. Follow the setup wizard to install PenSync.
3. PenSync registers a background startup task so it launches cleanly in your system tray when you sign in.

### 2. Tablet Installation
1. Install **`PenSync.apk`** on your Android tablet.
2. Enable **USB Debugging** in Android Developer Options if you plan to connect over USB.

### 3. Connect via USB (Recommended for Lowest Latency)
1. Plug your tablet into your PC with a quality USB data cable.
2. Open PenSync on your PC and click **Pair this tablet** (first-time setup), then tap **Approve** if the 6-digit codes match on both screens.
3. Next time you plug in, PenSync automatically opens on your tablet and connects!

### 4. Connect via Wi-Fi (Wireless Mode)
1. Ensure your PC and Android tablet are on the **same Wi-Fi network** (Private network profile).
2. Enable **Wi-Fi mode** on the Connection tab in the PenSync Windows app.
3. Select your PC on the tablet and tap **Connect** (or **Pair** on first use).

---

*Feedback is always welcome — reach out at **ar443203@gmail.com**.*

###### Keywords
*Android tablet as Windows drawing tablet, free Wacom alternative, Huion alternative, driverless Windows Ink tablet, stylus pressure tilt, Photoshop Lightroom Krita Blender companion, radial menu, palm rejection, upcoming zero-latency pen display.*
