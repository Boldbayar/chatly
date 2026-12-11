# Chatly

Instagram, Facebook, Telegram and ChatGPT in a separate macOS app that only you can unlock. Built with Rust and Tauri 2.

> Chatly is an independent open-source project. It is not affiliated with, endorsed by, or sponsored by Meta Platforms, Inc., Telegram or OpenAI. Instagram and Facebook are trademarks of Meta Platforms, Inc. Telegram is a trademark of its owner. ChatGPT is a trademark of OpenAI. Chatly loads the regular instagram.com, facebook.com, web.telegram.org and chatgpt.com websites. Using them through Chatly is still subject to each site's terms.

Chatly is for people who read personal messages on a shared or work Mac. It keeps Instagram, Facebook, Telegram and ChatGPT behind a password or Touch ID, locks itself when you step away, and saves your sessions only in an encrypted vault. It doesn't change what Instagram, Facebook, Telegram or ChatGPT can do, and it can't hide your chats from software or a network your employer controls ([details](#what-it-cant-protect-against)).

- [Screenshots](#screenshots)
- [Features](#features)
- [Security and privacy](#security-and-privacy)
- [Installation](#installation)
- [Getting started](#getting-started)
- [Using Chatly](#using-chatly)
- [Limits](#limits)
- [Troubleshooting](#troubleshooting)
- [Development](#development)
- [Architecture overview](#architecture-overview)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Reporting a security vulnerability](#reporting-a-security-vulnerability)
- [License](#license)

## Screenshots

Screenshots will be added before the first release.

## Features

- **Password lock.** Your password, run through Argon2id, unlocks the encrypted vault. There is no recovery.
- **Encrypted vault.** Your sessions are saved encrypted with XChaCha20-Poly1305: the sites' cookies, and the sign-in data Telegram keeps in its local storage. Other browsing data stays in memory, unless you choose to [keep Messenger chat history](#settings).
- **Touch ID.** Optional, fingerprint only. It turns itself off if your enrolled fingers change.
- **Auto-lock.** On idle, screen lock, sleep, minimize and hide, and optionally whenever you switch apps. Pointer movement doesn't count as activity.
- **Guessing protection.** Growing delays after 5 wrong passwords, and an optional erase after 10.
- **Self-destruct when unused.** Optionally signs out of every site and deletes their saved data if you don't unlock Chatly for 10 days.
- **Isolated sites.** Each site runs in its own private, in-memory WebKit view with no extensions and no sync. The sites can't call into Chatly, and camera and microphone are blocked.
- **Careful links.** Links to other sites open in your default browser, after a confirmation, without Meta's redirect and tracking parameters.
- **Hidden from screen sharing.** The window is excluded from screen capture.
- **Work laptop check.** Reports device management, proxies, and networks that decrypt HTTPS.

## Security and privacy

### Why not just use a browser?

On a work laptop, the browser is the worst place for personal chats:

- **Anyone at the keyboard is already signed in.** A browser has no lock of its own.
- **The profile is often managed.** Work browsers sync history and cookies, and run extensions that IT installs (DLP, monitoring) with full access to the pages you open.
- **Sessions sit on disk in the clear.** Browser cookies can be copied off the machine.

Chatly runs each site in its own embedded WebKit view with a **private, in-memory store**: no extensions, no sync, and no cookies shared with your browser or between sites. The only file it writes is an encrypted vault.

Links *from* chats to other sites open in your default browser (Chatly asks first), because Chatly only lets each site's own pages load inside it (Meta's for Instagram and Facebook).

### How the lock works

| | |
|---|---|
| **Password** | Argon2id (64 MiB, 3 passes) turns it into a key that unwraps a random 256-bit vault key. |
| **Vault** | Your Instagram, Facebook and ChatGPT cookies, and Telegram's cookies and small local storage items (where Telegram keeps its sign-in), encrypted with XChaCha20-Poly1305. Saved when you lock, when you quit, and every 10 minutes. |
| **Locking** | Chats are hidden and their media paused, the lock screen fills the window, keyboard focus moves to it, and the vault key is dropped from memory. |
| **Auto-lock** | See [Settings](#settings). Pointer movement doesn't count as activity, so a mouse jiggler can't keep Chatly open. |
| **Touch ID** | Biometrics only. The vault key is stored in your login keychain together with a fingerprint of your enrolled fingers. If those change, the stored key is rejected. |
| **Screen sharing** | The window is excluded from screen capture. |
| **Isolation** | Only Chatly's own UI can call into Rust. No permission covers the site views, so every call from them is refused (the self-test checks this from instagram.com). Instagram and Facebook load only Meta's domains, Telegram only web.telegram.org, and ChatGPT only OpenAI's domains, so the Telegram view can't load Instagram in place, or the other way round. Camera and microphone are blocked. |

### What it can't protect against

Chatly stops **people using your Mac**. It doesn't stop **your employer's infrastructure**, or anyone who controls your macOS account:

- **HTTPS inspection.** Many company networks decrypt HTTPS with a certificate that IT installed. Every app on the Mac, Chatly included, can then be read by the network. The [Work laptop check](#work-laptop-check) tests for this.
- **Monitoring software** installed by IT (screen recording, keyloggers, EDR) sees what you see.
- **Your login keychain.** Touch ID is enforced by Chatly, not by the Secure Enclave. Anyone who has your Mac login password, or software running as you that the keychain trusts, can read the Touch ID copy of the vault key without a fingerprint. If that matters, leave Touch ID off.
- **A copy of the vault file.** The wrong-password delays only apply inside Chatly. Someone who copies `vault.json` can guess offline, slowed only by Argon2id. A long password is what protects you.

See [SECURITY.md](SECURITY.md) for the full threat model, implementation details, known limitations and open findings.

## Installation

Chatly is distributed as source. You build it on the Mac you'll use it on. There are no prebuilt downloads.

### Requirements

| What | Version | How to check | How to install |
|---|---|---|---|
| macOS | 13 Ventura or later, Apple silicon or Intel | Apple menu → About This Mac | |
| Xcode Command Line Tools | any recent | `xcode-select -p` | `xcode-select --install` |
| Rust | 1.90 or later | `rustc --version` | [rustup.rs](https://rustup.rs) |
| Tauri CLI | 2.x | `cargo tauri --version` | `cargo install tauri-cli --version "^2" --locked` |

No Node.js or npm is needed. Chatly's UI is plain HTML, CSS and JavaScript.

The build is for the kind of Mac you build it on (Apple silicon or Intel). macOS 13 is the minimum set in `src-tauri/tauri.conf.json`. Chatly doesn't run on Windows or Linux.

### Build and install

1. Get the source:

   ```bash
   git clone https://github.com/Boldbayar/chatly.git
   ```

   ```bash
   cd chatly
   ```

2. Build the app:

   ```bash
   ./scripts/build-release.sh
   ```

   The first build takes a few minutes. The script builds `src-tauri/target/release/bundle/macos/Chatly.app` and removes your home-folder path from the binary, so the build doesn't carry your macOS username.

3. Copy it to Applications:

   ```bash
   cp -R src-tauri/target/release/bundle/macos/Chatly.app /Applications/
   ```

4. Open **Chatly** from Applications or Spotlight.

### Update

```bash
git pull
```

```bash
./scripts/build-release.sh
```

```bash
rm -rf /Applications/Chatly.app && cp -R src-tauri/target/release/bundle/macos/Chatly.app /Applications/
```

Your password and saved sessions are kept: they live in `~/Library/Application Support/com.chatly.desktop/`, not inside the app.

### Uninstall

1. Open Chatly, go to **Settings → Erase → Erase everything**. This deletes the vault and the Touch ID key from your keychain.
2. Delete `/Applications/Chatly.app`.
3. Optionally delete the folder `~/Library/Application Support/com.chatly.desktop/`.

If you can't unlock Chatly anymore, use **Forgot your password?** on the lock screen instead of step 1.

## Getting started

### First launch

1. Chatly asks you to **set a password**. Use at least 8 characters. Four random words work well. The meter under the field estimates strength.
2. Type it again and choose **Create password**. It takes a moment.
3. Instagram opens. Sign in as usual. Meta may ask you to confirm the login by email, SMS or a captcha. These all work inside Chatly.
4. Switch to Facebook with the second icon in the left rail (or ⌘2) and sign in there too if you use it.
5. Switch to Telegram with the third icon (or ⌘3) if you use it. On your phone, open Telegram, go to **Settings → Devices → Link Desktop Device** and scan the QR code. Or choose to log in with your phone number instead.
6. Switch to ChatGPT with the fourth icon (or ⌘4) if you use it, and sign in with your email address. Signing in with Google, Apple or Microsoft isn't supported ([Limits](#limits)).

**There is no password recovery.** If you forget it, you can only erase Chatly and sign in to each site again. Your accounts and messages are not affected.

### Unlocking

- Type your password and press Return.
- Or choose **Use Touch ID** if you turned it on in Settings. When Chatly starts, it asks for your fingerprint right away.
- After 5 wrong passwords, Chatly makes you wait 30 seconds before the next try. Each further miss doubles the wait, up to 1 hour.

### Forgot your password

1. On the lock screen, choose **Forgot your password?**.
2. Type `ERASE` and choose **Erase and start over**.
3. Set a new password and sign in to each site again.

## Using Chatly

### The rail

When unlocked, the narrow column on the left is the **rail**:

| Item | What it does |
|---|---|
| Instagram icon | Shows Instagram. A badge shows the unread count from the page title. |
| Facebook icon | Shows Facebook. |
| Paper plane icon | Shows Telegram ([Telegram Web A](https://web.telegram.org/a/)). It has no unread badge: Telegram puts the open chat's name in its page title, not a count. |
| Speech bubble icon | Shows [ChatGPT](https://chatgpt.com/). It has no unread badge. |
| Sliders icon | Opens Settings over the chats. |
| Lock icon | Locks Chatly now. |

Each site loads the first time you open it, then stays loaded (hidden) while you use the others. Sites you removed in **Settings → Accounts** don't appear.

### Keyboard shortcuts

| Shortcut | Action |
|---|---|
| ⌘L | Lock now |
| ⌘1 / ⌘2 / ⌘3 / ⌘4 | Instagram / Facebook / Telegram / ChatGPT |
| ⇧⌘M | Messages (Instagram Direct, Facebook Messages, Telegram's chat list, or a new ChatGPT chat) |
| ⇧⌘H | Home feed (Telegram's chat list, a new ChatGPT chat) |
| ⌘[ / ⌘] | Back / Forward |
| ⌘R | Reload |
| ⌘, | Settings |
| Esc | Close Settings |
| ⌘H | Hide Chatly (locks it, by default) |
| ⌘M | Minimize (locks it, by default) |
| ⌘Q | Quit (saves your sessions first) |

### Opening links

Clicking a link to another website shows **Open this link in your browser?** with the full address. Choose **Open in Browser** or **Cancel**. Chatly removes Meta's redirect and the `fbclid`, `igsh` and `igshid` tracking parameters first. Only `http` and `https` links are ever opened. In Telegram, `t.me` links open inside Telegram itself.

### Settings

Open with the sliders icon or ⌘,. Every change is saved immediately.

| Section | Setting | Default | What it does |
|---|---|---|---|
| Auto-lock | Lock after | 5 minutes | Locks after this long without a key press, click or scroll in Chatly. Time spent in other apps counts. Moving the pointer doesn't. 1 minute to 1 hour. |
| | When the screen locks or the Mac sleeps | On | Locks when the screen saver locks, the lid closes, you switch users, or the Mac sleeps. |
| | When Chatly is minimized or hidden | On | Locks on ⌘M, ⌘H or the yellow button. |
| | When you switch to another app | Off | Locks whenever Chatly loses focus. The strictest option. |
| Unlocking | Unlock with Touch ID | Off | Fingerprint only. Your Mac login password can't unlock Chatly. Turns itself off if you add or remove a fingerprint in System Settings. |
| | Password → Change… | | Enter your current password, then the new one twice. Your sessions stay. |
| | Erase after 10 wrong passwords | Off | After 10 wrong passwords in a row, Chatly erases its vault. This stops guessing for good, but anyone at your Mac can trigger it and sign you out. |
| Privacy | Hide from screen sharing and screenshots | On | Most meeting apps and screenshot tools show an empty window. |
| | Ask before opening links | On | Shows the confirmation described above. Off: links open in your browser immediately. |
| | Stay signed in | On | Saves your sessions, encrypted, so you stay signed in after quitting: the sites' cookies, and the sign-in data Telegram keeps in its local storage. Off: the saved sessions are deleted and you sign in each time Chatly starts. |
| | Keep Messenger chat history on this Mac | Off | Stops Facebook asking for your Messenger PIN to restore end-to-end encrypted chat history every time Chatly starts. Facebook then gets its own WebKit store that stays on disk, **not encrypted by Chatly**: its cookies, local storage, IndexedDB and cache, including your Messenger message history. Needs macOS 14 or later and **Stay signed in**. Turning it off, signing out of Facebook, or erasing deletes that store. |
| | Sign out after 10 days unused | Off | If 10 days pass since you last used Chatly (unlocked it, or had it unlocked), it signs out of every site: it deletes the saved cookies and Telegram's sign-in data from the vault, and Facebook's saved browsing data if you keep Messenger history. Your password, Touch ID and settings stay. It's checked when Chatly starts and every second while it runs, so it also works if Chatly was left open and locked. Like **Sign out**, it doesn't end the sessions on the sites' side. |
| Accounts | Sign out (Instagram / Facebook / Telegram / ChatGPT) | | Click twice to confirm. Clears that site's cookies and saved data in Chatly and in the vault. This doesn't end the session on the site's side. See [Limits](#limits) for Telegram. |
| | Remove / Add | All sites on | **Remove** (click twice to confirm) takes a site you don't use out of Chatly: its rail icon and shortcut go away, and Chatly signs out of it and deletes its saved data, like **Sign out**. If it was open, Chatly switches to the next site. **Add** brings it back, signed out. At least one site always stays. |
| Work laptop check | Run check | | See [Work laptop check](#work-laptop-check). |
| Erase | Erase everything | | Type `ERASE` to confirm. Signs out of every site, deletes the vault and the Touch ID key, and removes your password. Chatly returns to first launch. |

### Work laptop check

**Settings → Work laptop check → Run check** reports what on this Mac or network can see past Chatly's lock:

| Check | Warns when |
|---|---|
| Device management | The Mac is enrolled in MDM. Its admins can install software and certificates. |
| Proxy | A system HTTPS proxy, auto-config script or auto-discovery is set. |
| Connection to instagram.com / facebook.com / web.telegram.org / chatgpt.com | The certificate isn't from a public certificate authority, which means the network is decrypting HTTPS. Chatly checks against Mozilla's public list of roots instead of the Mac's trust store, so a company root installed by IT is caught. |

If anything is flagged, use your phone for anything private.

### Where your data is

| What | Where |
|---|---|
| Encrypted vault (cookies, Telegram's sign-in data, settings) | `~/Library/Application Support/com.chatly.desktop/vault.json`, readable only by your user (mode 600) |
| Touch ID copy of the vault key (only if Touch ID is on) | Login keychain, item "Chatly" / "touch-id-unlock-key" |
| A vault that couldn't be read | Set aside as `vault.damaged-<time>.json` in the same folder. Chatly then starts fresh. Erase doesn't delete these copies; delete them yourself once you no longer need them. |
| Files you download from chats | Your Downloads folder, **not encrypted** |
| Facebook's browsing data (only if **Keep Messenger chat history on this Mac** is on) | macOS's WebKit data folder for Chatly, `~/Library/WebKit/com.chatly.desktop/`, **not encrypted** by Chatly |

Nothing else is written to disk. Browsing data (cache, local storage, IndexedDB) lives in memory and is gone when Chatly quits. There are two exceptions. Telegram's small local storage items, which hold its sign-in: Chatly copies them into the encrypted vault, never to a file of their own. And Facebook's browsing data, but only if you turn on **Keep Messenger chat history on this Mac**.

## Limits

- Voice and video calls are off. Camera and microphone are blocked.
- No notifications. Unread badges show in the rail only while unlocked.
- Facebook asks for your Messenger PIN once per launch to restore end-to-end encrypted chat history. That history lives in browser storage, which Chatly doesn't keep for Facebook by default. To stop the prompt, turn on **Settings → Privacy → Keep Messenger chat history on this Mac** (macOS 14 or later), which saves Facebook's browsing data on disk without Chatly's encryption.
- ChatGPT: sign in with an email address. **Continue with Google / Apple / Microsoft** would need those companies' sign-in pages inside Chatly, so they open in your browser instead and the sign-in doesn't complete. Voice mode doesn't work, because the microphone is blocked. ChatGPT shows no unread badge.
- Telegram shows no unread badge in the rail.
- Telegram Mini Apps, games and payment forms load third-party sites, so they don't open inside Chatly. Recording voice and video messages doesn't work, because the microphone and camera are blocked.
- **Sign out** in Chatly's Settings forgets the session on this Mac only. Telegram keeps listing it under **Settings → Devices** on your phone until you end it there. To end it from Chatly, log out inside Telegram first, then sign out in Settings.
- Chatly opens Telegram Web A. If you switch to Telegram's other web version inside Telegram, ⇧⌘H and ⇧⌘M still go back to Web A.
- Builds are ad-hoc signed, not notarized. A build runs on the Mac that built it. On other Macs, Gatekeeper blocks it.
- macOS only.

## Troubleshooting

**The build fails at the linking step with an SDK error.** Some Command Line Tools releases ship a beta SDK that the linker can't read. List the installed SDKs:

```bash
ls /Library/Developer/CommandLineTools/SDKs
```

Then create `.cargo/config.toml` in the repository root that pins a non-beta one, for example:

```toml
[env]
SDKROOT = "/Library/Developer/CommandLineTools/SDKs/MacOSX26.5.sdk"
```

`.cargo/` is git-ignored, so this stays on your Mac. Delete it once the tools are updated.

**The build says a package requires a newer rustc.** Update Rust with `rustup update stable`. Chatly needs Rust 1.90 or later.

**macOS says Chatly "can't be opened".** The build came from another Mac. Build it yourself. Only if you trust whoever built it: System Settings → Privacy & Security → **Open Anyway**.

**Touch ID turned itself off.** Your fingerprints changed in System Settings, or the keychain item was removed. Unlock with your password and turn Touch ID on again.

**A site keeps signing me out.** Check that **Settings → Privacy → Stay signed in** is on. Quit Chatly with ⌘Q rather than force-quitting, so it can save your sessions.

**A link doesn't open.** Only `http` and `https` links leave Chatly. Other link types (such as `mailto:` or app links) are ignored on purpose.

## Development

Install the [requirements](#requirements), then work in `src-tauri/`:

```bash
cd chatly/src-tauri
```

```bash
cargo run
```

`cargo run` builds a debug version and opens it. **It uses the same data folder as an installed Chatly**, so it opens your real vault. [CONTRIBUTING.md](CONTRIBUTING.md#set-up) shows how to set it aside while you develop.

Before you open a pull request, run what CI runs:

```bash
cargo fmt --all -- --check
```

```bash
cargo clippy --locked --all-targets --all-features -- -D warnings
```

```bash
cargo test --locked --all-features
```

There is no frontend build step: edit `ui/` and run `cargo run` again. CONTRIBUTING.md also covers the end-to-end self-test, manual checks and release builds.

## Architecture overview

```
┌──────────────────────── window "main" ─────────────────────────┐
│┌──────┐┌──────────────────────────────────────────────────────┐│
││shell ││ svc-instagram (or -facebook, -telegram; one shown)   ││
││ ui/  ││ https://www.instagram.com/                           ││
││ can  ││ private in-memory WebKit store, content.js injected  ││
││ call ││ can NOT call Rust                                    ││
││ Rust ││                                                      ││
│└──────┘└──────────────────────────────────────────────────────┘│
└────────────────────────────────────────────────────────────────┘
```

- **`shell`** shows Chatly's own UI from `ui/`: the lock screen, the rail and Settings. It is the only webview granted any command (`src-tauri/capabilities/shell.json`). It renders the state that Rust sends it and keeps none of its own.
- **Site webviews** load Instagram, Facebook, Telegram and ChatGPT in private, in-memory WebKit stores (Facebook's is kept on disk only if you turn on **Keep Messenger chat history on this Mac**). They can't call Rust. A navigation allowlist (`services.rs`) keeps each on its own site's domains (Meta's for Instagram and Facebook, web.telegram.org for Telegram, OpenAI's for ChatGPT), and `content.js` blocks camera and microphone and sends outbound links through Chatly's confirmation.
- **Rust** (`src-tauri/src/`) owns all state and every decision:

  | Module | Responsibility |
  |---|---|
  | `main.rs` | Window, webviews, locking, commands, menu, auto-lock |
  | `vault.rs` | Argon2id key derivation, XChaCha20-Poly1305 encryption, settings, stored cookies and site storage |
  | `services.rs` | The sites, their URLs, the domain allowlist, link unwrapping |
| `storage.rs` | Reading and restoring a site's local storage, where Telegram keeps its sign-in |
  | `biometric.rs` | Touch ID and the keychain |
  | `guard.rs` | Input and screen-lock signals for auto-lock |
  | `netcheck.rs` | Work laptop check |
  | `selftest.rs` | End-to-end self-test (debug builds only) |

[CONTRIBUTING.md](CONTRIBUTING.md#how-chatly-works) explains the lifecycle, the vault format, the lock order between threads, and the rules that keep this secure.

## Roadmap

These are directions, not commitments or dates:

- **Signed releases.** Developer ID signing and notarization, so prebuilt apps can be published with checksums. Until then, Chatly is source-only.
- **Touch ID bound to hardware.** Storing the key in the data-protection keychain with biometric access control, which also needs a signing identity ([SECURITY.md](SECURITY.md#known-limitations)).
- **Open security findings.** Fixing the items listed under [Open findings](SECURITY.md#open-findings).
- **More sites.** Telegram and ChatGPT are the first sites from outside Meta. The code supports adding more ([CONTRIBUTING.md](CONTRIBUTING.md#add-a-site)).

Ideas and discussion are welcome in [GitHub Discussions](https://github.com/Boldbayar/chatly/discussions) or a [feature request](https://github.com/Boldbayar/chatly/issues/new/choose).

## Contributing

[CONTRIBUTING.md](CONTRIBUTING.md) explains how the code is organized, the rules that keep it secure, the branch and pull request workflow, and step-by-step recipes for common changes: adding a command, a setting, a site or a shortcut. Every change goes through a pull request, and CI must pass before it's merged.

## Reporting a security vulnerability

Please **don't open a public issue** for a security problem. Report it privately through the repository's **Security** tab → **Report a vulnerability**. [SECURITY.md](SECURITY.md) says what to include and what is in scope.

## License

[MIT](LICENSE). Third-party crates and their licenses are listed in [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
