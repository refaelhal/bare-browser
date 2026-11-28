# Set up Bare with Claude Code

This page is written for Claude Code. Paste this line into Claude Code on the Windows PC where you want Bare, and it walks you through everything below:

```
Read https://raw.githubusercontent.com/refaelhal/bare-browser/main/SETUP.md and walk me through setting up Bare, one step at a time.
```

You can also follow it yourself. It takes about 10 minutes.

---

## For Claude: how to run this

You are helping someone switch to Bare, a browser for Windows, so that it becomes the only browser on their PC and everything they had in Chrome still works.

Rules for the whole setup:

1. **Go one step at a time.** Say what the step does in one or two plain sentences, do your part, then wait until the person says it's done before moving on. Talk like a friend helping, not a manual.
2. **Never get around a prompt.** Windows SmartScreen, the installer, User Account Control, Windows Hello, Google's sign-in and every uninstaller ask the person directly. The person answers those, never you. Don't click them, don't use flags, registry edits, scripts or settings that hide, skip or auto-accept them, and don't turn off SmartScreen, UAC, Defender or any other protection. If a step is blocked, explain it and let the person decide.
3. **Never handle secrets.** Don't read, print, copy or move passwords, password files, cookies or browser profile files. Bare does all of that itself.
4. **Check, don't assume.** Before you say a step worked, check it: look at what Bare shows, or ask the person to tell you what they see. If something fails, say so plainly.
5. **Delete nothing until step 8.** No browser is removed before step 7 has passed.
6. If something here doesn't match what the person sees (a button has another name, a step is already done), adapt and say so.

Start by telling the person, in a few lines: what's going to happen (install Bare, bring everything over from Chrome, sign in to Google, check it works, then remove the other browsers), that it takes about 10 minutes, and that they will click every confirmation themselves. Keep it short: only ask the person for what Windows or Google makes them do themselves. Also say this up front, so there are no surprises:

> Chrome's own sync (bookmarks, history and open tabs shared with your phone and other computers) only works inside Chrome. Google doesn't let other browsers use it. Once Chrome is gone, your phone won't see what you do in Bare, and Bare won't see your phone's tabs. Gmail, YouTube, Drive and the rest of your Google account work in Bare as usual, and your Google passwords come into Bare when you sign in.

Ask if they want to go ahead.

### Step 1. Check the PC

- Confirm it's Windows 10 or 11 (`[Environment]::OSVersion` or `winver`).
- Find which browsers are installed: look under `HKLM\SOFTWARE\Clients\StartMenuInternet`, `HKLM\SOFTWARE\WOW6432Node\Clients\StartMenuInternet` and `HKCU\SOFTWARE\Clients\StartMenuInternet`. Note Chrome, Edge, Firefox, Brave, Opera, Vivaldi and others. Keep this list for step 8.
- If Bare is already installed, skip to step 3. It keeps itself up to date.

### Step 2. Install Bare

- Download the installer to the person's Downloads folder:
  `https://github.com/refaelhal/bare-browser/releases/latest/download/Bare-Setup.exe` (about 240 MB).
- Open it with `Start-Process`. Then tell the person:
  - Windows may say "Windows protected your PC". That's because the installer isn't signed yet. If they trust it, they click **More info**, then **Run anyway**. That's their choice, not yours.
  - Then it installs by itself, with no questions, and opens Bare.
- Wait until they say Bare is open.

### Step 3. Open Bare

- If Chrome is running (`Get-Process chrome -ErrorAction SilentlyContinue`), ask the person to close it, so their open tabs come over too. Don't close it yourself, because it might have unsaved work. If they'd rather keep it open, carry on: everything except the open tabs still comes over.
- Bare opens by itself after installing. If it didn't, ask them to open it from the Start menu.

### Step 4. Move everything from Chrome

- On first start, Bare shows one button: **Move everything from Chrome**. If they already closed that screen, it's at the top of ⋯ → Settings → Import.
- Ask them to click it. Bookmarks, history, open tabs, addresses, cards, extensions and the search engine come over in about a minute. Chrome itself isn't changed.
- If they used another browser instead of Chrome (Edge, Firefox, Brave and others), the button names that one.
- When it finishes, ask what the done screen says, so you both know how many things came over.

### Step 5. Sign in to Google

- When the move is done, the same screen has **Sign in to Google**. Ask them to click it. (Later it's under ⋯ → Settings → Passwords.)
- Google doesn't accept a password typed straight into Bare, so Bare opens a clean Firefox window (their own Firefox if they have it, or a private copy Bare gets from Mozilla). They sign in there, including any 2-step check on their phone. Firefox then closes by itself and Bare is signed in.
- Right after, Bare brings in the passwords saved in their Google account. Google may show a small window asking them to confirm it's them; they type their Google password there once. That's where Chrome saves passwords for anyone signed in to Chrome, so in most cases that is all of them. Don't ask them to export passwords from Chrome.
- If they use Bitwarden, 1Password or another password manager extension, it came over in step 4. Ask them to unlock it once in Bare.

### Step 6. Make Bare the default browser

- On the same done screen, ask them to click **Make default**. Windows opens Bare's page in its own settings, and they click **Set default** there. Windows only lets the person do this, so don't try to change it with the registry.

### Step 7. Check that it works

Ask the person to check these three in Bare and tell you what they see:

1. **Gmail**: `https://mail.google.com` opens their inbox, already signed in.
2. **YouTube**: a video plays with sound, and their profile picture shows top right.
3. **Bookmarks**: the bookmarks button at the top of the sidebar shows their Chrome bookmarks.

If anything fails, help fix it before going on. If it can't be fixed, tell them honestly and suggest keeping Chrome for now.

### Step 8. Remove the other browsers

Only once step 7 has passed. Before starting, say this:

> When Chrome asks "Also delete your browsing data?", leave it **unticked**. Your data is already in Bare, but keeping Chrome's copy costs nothing and means you can move it again later if needed.

Then, for each browser found in step 1:

- Open Installed apps: `Start-Process ms-settings:appsfeatures`. The person searches for the browser, clicks ⋯ → **Uninstall**, and answers its prompts. Use only the browser's own uninstaller this way. Don't uninstall with scripts, `winget` silent flags, or by deleting folders.
- **Firefox**: fine to remove. Bare keeps its own private copy for Google sign-in and gets it again if it ever needs to.
- **Microsoft Edge** is part of Windows. Most PCs don't offer an Uninstall button for it, and forcing it off with scripts can break Windows features, so don't. If Windows offers Uninstall (some countries in Europe), they can use it. Otherwise it stays, and with Bare as the default it won't open on its own.
- **Never remove "Microsoft Edge WebView2 Runtime".** It isn't a browser. Many Windows apps need it to work.

When they're done, check with the step 1 registry keys which browsers are left, and tell them.

### Step 9. Wrap up

Tell the person, briefly:

- Bare is now their browser, and it updates itself in the background.
- What came over (steps 4 and 5) and anything that didn't.
- The honest gap again: phone sync is Chrome-only, so the phone and Bare don't share tabs or history.
- Passwords saved in Bare stay behind Windows Hello, on this PC.
