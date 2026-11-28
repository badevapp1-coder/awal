# Awal: give your voice to Taqbaylit

*Created by app developer **Bessaoudi Abdellah**.*

Awal is an Android app that collects spoken Taqbaylit (Kabyle) with written transcriptions, to build
speech recognition for our language. You record short clips, type what you said, and send them.

## Download

Go to **[Releases](../../releases/latest)** and download the latest **`Awal-x.y.z.apk`** (currently `Awal-0.1.1.apk`).

Videos (in French):
- How to download and use Awal: https://www.youtube.com/watch?v=PsvaGo78plQ
- The project explained: https://youtu.be/i3VAcXUByDc

Already have an older version? Download the new APK and install it over the old one: your recordings are kept.

Requirements: Android 8.0 or newer, about 30 MB of free space, a microphone.

## Install

1. Open the downloaded `Awal-x.y.z.apk` (from your browser's downloads or your Files app).
2. Android may say the app comes from an unknown source. Tap **Settings**, turn on
   **Allow from this source**, then go back and tap **Install**.
3. If Play Protect warns about an unknown developer, tap **More details → Install anyway**.
   Awal is not on the Play Store yet, so this warning is expected.
4. Open **Awal**.

## User manual

### 1. Fill in the form and accept the terms (once, after installing)

You do this only once. Awal saves your answers, and every time you open the app afterwards it goes
straight to the recording page.


- The app opens in **French**. To change the language, tap Taqbaylit, English or العربية at the top of this
  screen. Later you can switch any time with the **🌐 FR** button at the top of the main screen, or in
  **Settings ⚙ → Language**.
- Read the terms carefully: what is collected and how it is used. **No phone number or location is collected.**
- Required (marked *):
  - **Your name** (first and last name). It is added to the files you send so your recordings can be
    identified. It stays private: it is never published or shared.
  - **I am 18 years old or older** and **I have read and accept the terms**.
- Optional (they help, but you can skip them): **village or commune**, **region**, **gender**, **age range**,
  and whether Taqbaylit is **your first language**. Tap a choice again to clear it.
- Tap **Accept and start**. You can change these details later in **Settings ⚙ → Your profile**.

### 2. Record a clip

1. A topic is shown under **Speak about this, in Taqbaylit**. Tap **Another topic** if you want a different one.
2. Tap **Start recording**. The first time, allow microphone access.
3. Speak in Taqbaylit (up to 30 seconds; a few sentences is best), then tap **Stop**.
4. Tap **Listen** to check it. Tap **Record again** to redo it or **Delete** to drop it.

The app checks each clip:
- **Too short**: record at least 2 seconds (the clip can't be sent).
- **No voice detected**: the recording is silent or only background noise (the clip can't be sent). Record again and speak clearly.
- **Very quiet**: hold the phone closer to your mouth.
- **Too loud (distorted)**: move the phone a bit away.

### 3. Write what you said

Type **exactly what you said, word for word, in Latin letters**. You must write **at least 2 words**:
the app won't send a clip with an empty transcript or only dots or symbols. If your text looks short for the length
of the recording, the app asks you to check that you wrote everything (you can still send).

Rules, so the data is correct:
- Write **only what you said**. Don't improvise, don't add or remove words.
- A word in French, English or another language is written **in that language**, as you said it. **Don't translate.**
- Speak **your own dialect**, as you speak at home. Words borrowed from other languages are fine.
Kabyle letters (č, ḍ, ǧ, ḥ, ɣ, ṛ, ṣ, ṭ, ɛ, ẓ…)
are on the top row of the Awal keyboard. You can switch to your phone keyboard in **Settings ⚙ → Keyboard**;
the Kabyle letters then appear in a bar under the text box.

Optional, under **About this recording**: tick **I used some French or Arabic words** if you did, and choose
the **background** (Quiet, Some noise, Noisy).

### 4. Send

> **Sending is final.** Once sent, a recording cannot be deleted or withdrawn. Your voice and transcription may be
> used commercially and published as an open dataset that anyone can use to train AI models. Your name and other
> information stay private. Read the [terms](TERMS.md) before you send.

- Tap **Save and send**. Awal asks you to confirm the terms: tick **I have read the terms carefully and give my
  full consent**, then tap **Continue**.
- Awal puts all your unsent clips into one `.zip` file and opens the share menu.
  Pick WhatsApp, Telegram, Gmail… and send it to the person who asked you to contribute.
- Back in Awal, answer **Did the file send?**
  - **Yes, sent**: the clips are marked as sent.
  - **No, keep them**: they stay on your phone, and you can send them later.
- **Save, send later** keeps the clip without sending. Find unsent clips under **Not sent** and use **Send all**.

### 5. History and recording log

- **History** lists the recordings on this phone with their status (Sent / Not sent). You can play or delete them.
- **Recording log** (in Settings) is a permanent list of every recording made on this phone, with filters by
  status, length and period. It does not keep audio or text.

### 6. Settings ⚙

| Section | What you can do |
|---|---|
| Appearance | App theme: System, Light or Dark. App language. |
| Keyboard | Awal keyboard or phone keyboard, layout, keyboard colours, vibrate on key press. |
| Recordings | Keep a copy after sending, or delete sent recordings from the phone to free space. |
| Your profile | Your name, village, region, gender, age range, first language, and your **Contributor ID** (tap **Copy**). |
| Privacy | Read the terms, or **Stop and erase this phone's data**. |
| Contact | **Contact the developer** (see below). |

### 7. Contact the developer

**Settings ⚙ → Contact → Contact the developer** opens a form:

1. Choose a subject: **General question**, **App development or improvement**, **Commercial inquiry**
   or **Feature to add**.
2. Optionally add your name and an email or phone number for the reply.
3. Write your message and tap **Send message**. Your email app opens with the message ready: tap **Send** there.

You can also write directly to **badevapp1@gmail.com**.

## Terms and privacy

Full terms: **[TERMS.md](TERMS.md)**. In short:

- Recordings stay on your phone until **you** choose to send them. The app does not upload anything by itself.
- **Only your voice and transcription** can be shared: they may be used commercially and published as an
  **open dataset that anyone can use to train AI models**.
- **Your name and all your other information stay private.** They are kept only by the developer and are
  never published, sold or shared.
- **Once sent, a recording cannot be deleted or withdrawn.** Read the terms carefully before you send.
- **Stop and erase this phone's data** deletes everything stored on the phone. It does not affect recordings
  already sent.

## Problems?

- **"App not installed"**: delete any older Awal first, and check you have enough free space.
- **No sound recorded**: check that Awal has microphone permission (Android Settings → Apps → Awal → Permissions).
- **Nothing happens after Send**: install a messaging or email app (WhatsApp, Telegram, Gmail…).

Tanemmirt! Thank you for your voice.
