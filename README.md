<p align="center">
  <img src="assets/dialo-logo.svg" alt="Dialo" width="112" height="112">
</p>

<h1 align="center">Dialo</h1>

<p align="center">
  <b>A voice AI that answers your real phone calls.</b><br>
  It takes the message, writes notes while the call is going on, and lets you review and teach it later.
</p>

<p align="center">
  <a href="https://dialo.hasanraiyan.me">Website</a> ·
  <a href="https://github.com/hasanraiyan/dialo-releases/releases/latest">Latest Download</a> ·
  <a href="#installation-and-setup">Installation & Setup</a> ·
  <a href="#meeting-mode">Meeting Mode</a>
</p>

<p align="center">
  <img src="assets/01-home-live.png" alt="Dialo on Android during a call" width="190">
  <img src="assets/03-conversation.png" alt="A saved call with the AI's notes" width="190">
  <img src="assets/04-assistant.png" alt="The assistant proposing a change that waits for approval" width="190">
</p>

<p align="center">
  <img src="assets/win-3-history-open.png" alt="Dialo for Windows: a call with the AI's notes and the conversation" width="760">
</p>

---

## Download

Get the latest installers from the **[Releases page](https://github.com/hasanraiyan/dialo-releases/releases/latest)**:

- **Windows:** `Dialo-Setup-<version>.exe` (recommended per-user installer, no admin rights required) or `Dialo-Portable-<version>.zip`
- **Android:** `Dialo-<version>.apk` (signed Android app)
- **Checksums:** `SHA256SUMS.txt`

> You need **both** apps: the Windows app runs the AI and audio bridge, and the Android app connects your phone to it.

---

## Requirements

| Component | What you need |
|---|---|
| **Laptop** | Windows 11, [VB-CABLE](https://vb-audio.com/Cable/) virtual audio device, and Windows **Phone Link** (paired to your phone for SIM call audio) |
| **Phone** | Android 8 or newer |
| **Network** | Phone and laptop on the **same Wi-Fi** |
| **AI Provider** | Your own API key for **Google Gemini**, **OpenAI**, or an OpenAI-compatible service (the chat assistant also supports **Anthropic Claude**) |

---

## Installation and Setup

### Step 1: Install VB-CABLE & Dialo on Windows
1. Download and install **[VB-CABLE](https://vb-audio.com/Cable/)** (restart Windows if prompted).
2. Download and run **`Dialo-Setup-<version>.exe`** from the [latest release](https://github.com/hasanraiyan/dialo-releases/releases/latest).
3. Open **Dialo**, go to the **Agents** tab, and add your AI provider API key (keys are stored locally in **Windows Credential Manager**, never sent to the phone).

### Step 2: Install Dialo on Android
1. Download **`Dialo-<version>.apk`** on your Android phone from the [latest release](https://github.com/hasanraiyan/dialo-releases/releases/latest).
2. Tap the APK to install (allow *"Install unknown apps"* for your browser if Android asks).
3. Open **Dialo** and grant the Phone, Contacts, Call Log, Camera, and Notification permissions.

### Step 3: Pair Phone & Laptop (One-time)
1. Make sure both devices are on the **same Wi-Fi**.
2. In the **Windows** app, open the **Phone** tab and click **Pair a phone** to show a one-time QR code.
3. On the **Android** app, go to **Settings → Scan QR code** and scan it (the code expires after 5 minutes).
4. Tap **Connect** on the phone's Home screen.

### Step 4: Keep Other Laptop Audio Out of Calls
By default, Dialo captures speaker loopback—which would send music or video audio from your laptop into the call. To isolate only the phone call:
1. In Dialo's **Audio** tab, click **Capture only the call** (selects `CABLE In 16ch [Loopback]`).
2. In **Windows Settings → Sound → Volume mixer**, set **Phone Link's output** to `CABLE In 16ch`.

### Step 5: Make or Answer a Call
Call your SIM number (or dial out from the app). Answer manually or enable auto-answer in the **Phone** tab—the live transcript and AI notes appear on both devices, and everything is saved in **History** afterward.

---

## Meeting Mode (Google Meet, Zoom, Teams)

No phone required:
1. Set **Output (virtual mic)** to `CABLE Input`.
2. Set **Capture** to the *Loopback* of the speakers or headphones your meeting plays to (use headphones to avoid echo).
3. In Meet, Zoom, or Teams, set your microphone to `CABLE Output (VB-Audio Virtual Cable)`.
4. Pick **Meeting Participant** or **Meeting Note-Taker** and press **Start AI**.

---

## Privacy & Legal Notes

- **Keys stay on your laptop:** API keys live in Windows Credential Manager and are never sent to the phone.
- **Local storage:** Call history, transcripts, and recordings are stored on your laptop in `%APPDATA%\SimAiGateway` (and a private local copy on the phone that you can clear anytime in Settings).
- **Call recording & AI disclosure:** Laws vary by region (one-party vs. all-party consent). Keep AI disclosure enabled where required.
- **Verify downloads:** You can verify any release file against `SHA256SUMS.txt` on the release page.
