

# audio-video-sync

I set this up on my Nothing Phone to run two separate, completely silent recorders in the background using **Key Mapper**, **MacroDroid**, **XSCamera**, and **Termux**.

One button combo handles audio (`AudioSync.`), and another handles front-camera video with audio (`VideoSync.`). There is no preview window, no overlay, no shutter sound, and no screen wake—just Android's green privacy dot. Everything goes into hidden folders with `.nomedia` files so nothing shows up in Gallery or Google Photos.

---

## How it works

### Audio (`AudioSync.`)
1. Press your first button combo in Key Mapper.
2. Key Mapper runs the `AudioSync.` shortcut in MacroDroid.
3. MacroDroid flips a toggle variable on or off.
4. When ON, it records audio straight into `Documents/.audio_logs/`.
5. Press the same combo again to stop and save the file.

### Video (`VideoSync.`)
1. Press your second button combo in Key Mapper.
2. Key Mapper runs the `VideoSync.` shortcut in MacroDroid.
3. MacroDroid flips a separate variable called `is_video_recording`.
4. If it flips to **True**, MacroDroid launches XSCamera's `TransparentActivity` (records front-camera video + audio silently in the background).
5. If it flips to **False**, MacroDroid launches XSCamera's `ShortcutStopActivity` to stop recording.
6. MacroDroid waits **4 seconds** so XSCamera can finish saving and release the `.mp4` file.
7. MacroDroid moves the `.mp4` file from `.audio_logs/` into `.video_logs/`.

---

## What you need (no root required)

### MacroDroid
1. Turn on its **Accessibility Service**.
2. Set battery usage to **Unrestricted**.
3. Allow **All files access** (needed to move `.mp4` files).
4. Allow **Display over other apps**.

### Key Mapper
1. Turn on its **Accessibility Service**.
2. Set battery usage to **Unrestricted**.

### XSCamera (`me.jagar.xscamera2`)
1. Allow **Camera**, **Microphone**, and **Storage** permissions.
2. Set battery usage to **Unrestricted**.

### Termux (F-Droid version recommended)
1. Install Termux from F-Droid.
2. Run `termux-setup-storage` once and tap **Allow**.

---

## Step 1: Create the hidden folders in Termux

Starting a folder name with a dot (`.`) and adding an empty `.nomedia` file keeps Android's media scanner out of it.

1. Open **Termux**.
2. Run:

    termux-setup-storage

3. Create both hidden folders:

    mkdir -p /storage/emulated/0/Documents/.audio_logs
    mkdir -p /storage/emulated/0/Documents/.video_logs

4. Add `.nomedia` inside both folders:

    touch /storage/emulated/0/Documents/.audio_logs/.nomedia
    touch /storage/emulated/0/Documents/.video_logs/.nomedia

5. Check that both `.nomedia` files are there:

    ls -la /storage/emulated/0/Documents/.audio_logs/ /storage/emulated/0/Documents/.video_logs/

---

## Step 2: Set up `AudioSync.`

Keep this completely separate from the video macro so you can run one without messing up the other.

1. Open **MacroDroid**.
2. Create a new macro named `AudioSync.`.
3. Add **Empty Trigger**.
4. Under **Actions**, create a Boolean toggle variable (don't reuse `is_video_recording`).
5. Set it to start and stop background audio recording, saving directly to:
   `/storage/emulated/0/Documents/.audio_logs/`
6. Save and enable the macro.
7. Open **Key Mapper** and create a new key map.
8. Record the button combo you want for audio.
9. Add Action -> `Launch app shortcut` -> `MacroDroid Shortcut` -> `AudioSync.`.
10. Save the key map.

---

## Step 3: XSCamera settings

1. Open **XSCamera**.
2. Go to **Settings**.
3. Set **Camera** to **Front camera**.
4. Turn **Record Audio** **ON**.
5. Set **Privacy Mode** to **`Nothing`** (no preview, no black screen, no overlay).
6. Turn **Save to Gallery** **OFF**.
7. Turn **Shutter sound / Flash / Vibration** **OFF**.
8. Set **Storage Directory** to `/storage/emulated/0/Documents/.audio_logs/` (temporary drop folder before MacroDroid moves `.mp4` files to `.video_logs/`).

---

## Step 4: Build `VideoSync.` in MacroDroid

1. Open **MacroDroid**.
2. Create a new macro named `VideoSync.`.
3. Add **Empty Trigger**.
4. Add Action 1: **Set Global Variable (Boolean)** -> `is_video_recording` -> `(INVERT)`.
5. Add Action 2: **If** -> `is_video_recording = True`.
6. Inside **If**, add: **Launch Activity** -> `XSCamera` -> `TransparentActivity`.
7. Add **Else**.
8. Inside **Else** (1st), add: **Launch Activity** -> `XSCamera` -> `ShortcutStopActivity`.
9. Inside **Else** (2nd), add: **Wait Before Next Action** -> `4 seconds` (under the `Macros` category).
10. Inside **Else** (3rd), add: **File Operation -> Move (Videos)**.
    - From: `/storage/emulated/0/Documents/.audio_logs/`
    - To: `/storage/emulated/0/Documents/.video_logs/`
    - Pick **Move**, not **Copy**.
11. Add **End If**.
12. Save and enable `VideoSync.`.

---

## Step 5: Link `VideoSync.` in Key Mapper

1. Open **Key Mapper**.
2. Create a **separate** key map with a different button combo from `AudioSync.`.
3. Add Action -> `Launch app shortcut` -> `MacroDroid Shortcut` -> `VideoSync.`.
4. Save the key map.
5. Press the combo once to start (only the green dot shows up).
6. Wait 5 seconds, then press it again to stop.
7. Wait another 4–5 seconds, then check `.video_logs/`.

---

## Useful Termux commands

List audio recordings:

    ls -la /storage/emulated/0/Documents/.audio_logs/

List video recordings:

    ls -la /storage/emulated/0/Documents/.video_logs/

Find the 10 newest `.mp4` files anywhere in shared storage:

    find /storage/emulated/0/ -maxdepth 4 -iname "*.mp4" -printf "%T@ %Tc %p\n" 2>/dev/null | sort -nr | head -n 10

---

## Common issues

### Video ends up in both folders
1. Increase `Wait Before Next Action` inside `Else` from `2 seconds` to `4 seconds` (or `6` for longer videos).
2. Double-check that the File Operation is set to **Move**, not **Copy**.

### Video didn't move at all
1. Open **MacroDroid -> System Log** and check for permission errors or typos.
2. Confirm the destination path is exactly `/storage/emulated/0/Documents/.video_logs/`.

### Button combo stopped working
1. Check that **Accessibility** is still ON for both MacroDroid and Key Mapper.
2. Confirm battery optimization is set to **Unrestricted**.
3. On Nothing OS, lock both apps in the Recents screen.

### Nothing shows up in Gallery
1. That's intentional—the `.` folder name and `.nomedia` file hide them from media scanners.

---

## Backing up the macros

1. Open **MacroDroid** -> `AudioSync.`.
2. Tap the three-dot menu (`⋮`) -> **Share** -> **Save to local storage**.
3. Save to `Download` as `AudioSync.macro`.
4. Do the same for `VideoSync.` as `VideoSync.macro`.
5. Upload both to `macros/AudioSync.macro` and `macros/VideoSync.macro`.

---

## Note

Shared for personal automation, backups, and learning. Follow your local recording consent laws, and check exported `.macro` files before uploading to a public repo so you don't accidentally include personal info or recordings.

