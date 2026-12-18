<p align="center"><img src="assets/banner.png" alt="BI Scroll" width="760"></p>

# Get BI Scroll

BI Scroll is a private business intelligence notebook for your desktop. Keep business profiles,
contacts, people, financial relationships and documents in one place, research them with Claude
when you want to, and approve every finding yourself. Your data is encrypted on your computer and
only leaves it, still encrypted, if you turn on syncing.

This repository is where you download the app. Source code is kept private.

## Download

Go to the **[latest release](https://github.com/G33l0/Get-BI-Scroll/releases/latest)** and download
the file for your computer:

| Your computer | Download this file |
|---|---|
| Windows 10 or 11 | `BI.Scroll_<version>_x64-setup.exe` (or the `.msi` if your company prefers it) |
| Mac with Apple Silicon (M1, M2, M3, M4) | `BI.Scroll_<version>_aarch64.dmg` |
| Mac with an Intel processor | `BI.Scroll_<version>_x64.dmg` |
| Linux (Ubuntu, Debian) | `BI.Scroll_<version>_amd64.deb` |
| Linux (Fedora, openSUSE) | `BI.Scroll-<version>-1.x86_64.rpm` |
| Linux (any other) | `BI.Scroll_<version>_amd64.AppImage` |

Not sure which Mac you have? Click the Apple menu > **About This Mac** and look at "Chip" or "Processor".

You can ignore the `.app.tar.gz` files. They're used for automatic updates.
`SHA256SUMS.txt` lists a checksum for every file if you want to check your download.

### Installing

- **Windows:** run the `.exe`. Windows may say "Windows protected your PC" because the app isn't
  code-signed yet. Click **More info**, then **Run anyway**.
- **Mac:** open the `.dmg` and drag BI Scroll into Applications. The first time you open it, macOS
  may say it can't be opened. Go to **System Settings > Privacy & Security**, scroll down and click
  **Open Anyway**.
- **Linux:** install the `.deb` or `.rpm` with your software installer, or make the `.AppImage`
  executable and run it. BI Scroll needs a system keychain such as GNOME Keyring or KWallet.

Every install includes **BI Scroll - Getting Started.txt** next to the app with the steps below.
On a Mac it's inside the app (right-click BI Scroll > Show Package Contents > Contents > Resources).
You can also [read it here](BI%20Scroll%20-%20Getting%20Started.txt).

---

## Step by step: set up your app lock PIN

<img src="assets/choose-pin.png" alt="Choosing a PIN" width="420" align="right">

The first time you open BI Scroll it walks you through three short steps.

1. **Create a password.** At least 10 characters, mixing letters with numbers or symbols. Type it
   twice and click **Create encrypted scroll**. It protects your data and is your backup way in.
2. **Save your recovery code.** BI Scroll shows a code like `ABCD-EFGH-JKLM-NPQR-STUV` only once.
   Write it down or keep it in a password manager. It's the only way back in if you forget your
   password. Tick the box and click **Next: choose your PIN**.
3. **Choose your 4-digit PIN.** Enter 4 digits, then the same 4 digits again. BI Scroll opens.

From then on you unlock with your PIN, using the keypad or your keyboard.

- BI Scroll locks itself when you're away. **Ctrl+L** (**Cmd+L** on Mac) locks it straight away.
  Change the timing in **Settings > Security > Automatic lock**.
- After each wrong PIN you'll see how many tries are left. After **5 wrong PINs** the PIN switches
  off for safety: unlock with your password and choose a new PIN.
- **Use password instead** is always on the lock screen.
- Change your PIN any time in **Settings > Security > PIN > Change PIN**.
- Forgot your password? Click **Forgot password? Use recovery code** on the password screen.

Your PIN only works on the computer where you set it. If you lose both your password and your
recovery code, your data can't be opened by anyone.

<br clear="right">

<p align="center"><img src="assets/pin-lock.png" alt="The PIN lock screen" width="560"></p>

---

## Step by step: sync your data through a private GitHub repository

Syncing keeps the same records on several computers. Everything is encrypted with your **sync
passphrase** before it leaves your computer, so GitHub only ever stores scrambled data. BI Scroll
only syncs to a **private** repository.

You need a free [GitHub account](https://github.com/signup) and a sync passphrase you'll use on
every computer (it's separate from your app password).

### On your first computer

1. Open BI Scroll and click **Synchronization** in the left menu.
2. Under **Sync method** choose **Private GitHub repository**.
3. Click **Set passphrase**, type a strong passphrase twice and click **Save**. Write it down:
   you'll need exactly the same one on your other computers.
4. Click **Sign in with GitHub**.
   - Keep the repository name `bi-scroll-sync` or type another. If it doesn't exist yet, BI Scroll
     creates it as a private repository in your account.
   - Click **Continue**. BI Scroll shows a short code and a link.
   - Open the link ([github.com/login/device](https://github.com/login/device)), sign in if asked,
     type the code and click **Authorize**.
   - Go back to BI Scroll. The window closes by itself once GitHub confirms.
5. Click **Sync now**.
6. Optional: under **Automatic sync**, choose how often BI Scroll should sync by itself.

### On each other computer

1. Install BI Scroll and set up its own password, recovery code and PIN.
2. Go to **Synchronization** and choose **Private GitHub repository**.
3. Click **Set passphrase** and enter the **same** passphrase as on your first computer.
4. Click **Sign in with GitHub** with the **same** GitHub account and repository name.
5. Click **Sync now**. Your records download and stay in step from then on.

### If the sign-in window asks for an "OAuth app Client ID"

Some versions need you to connect your own GitHub OAuth app. It takes about two minutes, once:

1. On GitHub click your profile picture > **Settings** > **Developer settings** > **OAuth Apps** >
   **New OAuth App**.
2. Fill in:
   - **Application name:** `BI Scroll`
   - **Homepage URL:** `https://github.com/G33l0/Get-BI-Scroll`
   - **Authorization callback URL:** `https://github.com/login/device`

   BI Scroll doesn't use these addresses, but GitHub asks for them.
3. Click **Register application**, tick **Enable Device Flow** and click **Update application**.
4. Copy the **Client ID** (it starts with `Ov23li`). You don't need a client secret.
5. Paste it into BI Scroll's sign-in window and continue from step 4 above. Use the same Client ID
   on all your computers.

### Good to know

- If two computers change the same record, BI Scroll keeps the newest change and lists the clash
  under **Synchronization > Conflicts** so you can pick the version you want.
- BI Scroll makes an encrypted backup before each sync. You can also make one any time under
  **Backups**.
- Don't want to use GitHub? Choose **Shared folder** instead and pick the same folder on every
  computer, for example in Dropbox, OneDrive, Google Drive or iCloud Drive. Use the same sync
  passphrase everywhere.

---

## Step by step: bring in your existing business records

A new BI Scroll database starts empty. If you already have records in a MASTER `.txt` file:

- **From GitHub (private repositories work too):** sign in first under **Synchronization > Sign in
  with GitHub**, then go to **Reports > Import MASTER database from GitHub**, check the account,
  repository, branch and file path, and click **Download and import**.
- **From your computer:** go to **Reports > Import legacy MASTER database (.txt)** and pick the file.

Businesses already in BI Scroll are skipped, never overwritten. Each profile has its own database,
so import into every profile that needs the records.

---

<p align="center"><img src="assets/dashboard.png" alt="The BI Scroll dashboard" width="760"></p>
