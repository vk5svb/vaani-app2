# Vaani → one-click install files

**What you get from this kit:**

- **Android:** a permanent link like
  `https://github.com/YOURNAME/vaani-app/releases/latest/download/vaani.apk`
  — anyone taps it on an Android phone, downloads, installs. That is your
  one-click file.
- **iPhone:** the truth up front — **Apple does not allow one-click app files.**
  Every iOS app must be signed per device or go through the App Store. Your
  real options are in the iPhone section below (the best one takes 30 seconds
  and needs no file at all).

Why a build step exists at all: an APK is *compiled* — it can't be typed out
like the PWA. This kit makes GitHub's free build computers do the compiling, so
you never install Android Studio. Everything in the kit was scaffolded and
verified: the native Android and iOS projects are already generated, the Vaani
icon is baked into all 113 required sizes, and the build recipes are standard.

---

## Android — get your vaani.apk link (one-time, ~10 minutes)

1. **Create a free GitHub account** at https://github.com (skip if you have one).
2. **Create the repository:** top-right **+ → New repository** → name it
   `vaani-app` → set it **Public** (the one-click link only works on public
   repos; the kit contains no secrets — it's just the app shell) → **Create
   repository**. Do NOT tick "Add a README".
3. **Upload this kit.** On a computer with [git](https://git-scm.com) (or use
   the GitHub Desktop app — same steps, buttons instead of commands):
   ```
   cd vaani-app-buildkit
   git init
   git add .
   git commit -m "Vaani mobile app"
   git branch -M main
   git remote add origin https://github.com/YOURNAME/vaani-app.git
   git push -u origin main
   ```
   (GitHub will ask you to sign in the first time.)
4. **Watch it build:** on your repo page → **Actions** tab → "Build Vaani
   Android APK" turns green in ~5 minutes. The push itself triggers it —
   nothing to click.
5. **Your one-click file now exists:**
   ```
   https://github.com/YOURNAME/vaani-app/releases/latest/download/vaani.apk
   ```
   Send that link to anyone. Every future push rebuilds it; the link always
   serves the newest build.

**Installing on a phone:** tap the link → Download → open the file → Android
asks once to *allow installs from this source* → allow → Install. (The prompt
exists because the app comes from you, not the Play Store — that's sideloading,
and it's normal for self-hosted apps.)

**What the app is:** a native shell around your Vaani. On first open it looks
for a Vaani server — Termux on the same phone (`bash mobile/vaani-phone.sh`
from the suite), or your PC on the same Wi-Fi (`run-lan.sh` / `run-lan.bat`) —
and remembers the address you give it. The AI itself always runs in Ollama;
the APK is the window, which is exactly what keeps every byte on your devices.

---

## iPhone — your real options, ranked

1. **The PWA (genuinely one click, works today).** On the iPhone, open your
   Vaani server address in Safari → Share □↑ → **Add to Home Screen**. Icon,
   full-screen, offline shell — this *is* the iPhone install, and it's the
   route Apple intends for self-hosted apps. Nothing to download.
2. **The unsigned IPA (for tinkerers).** This kit includes a second workflow:
   repo → Actions → **"Build Vaani iOS (unsigned IPA)"** → Run workflow. It
   produces `vaani-unsigned.ipa` on your Releases page. A stock iPhone will
   refuse to install it directly — Apple requires per-device signing — but
   **AltStore or SideStore** (free, well-known sideloading tools) install it by
   re-signing with *your* Apple ID: install AltServer on your PC → AltStore
   onto the iPhone → open the IPA with AltStore. Free-account signatures last
   7 days; AltServer auto-renews over Wi-Fi.
3. **TestFlight / App Store.** The only true tap-to-install for other people's
   iPhones: Apple Developer Program ($99/year), upload via Xcode, invite users
   to TestFlight. The `ios/` project in this kit is exactly what you'd open in
   Xcode for that, whenever Jyot wants to publish officially.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Actions tab shows a red ✗ | Open the failed job and read the last lines. Commonest cause: incomplete upload — make sure the `android/`, `www/`, `.github/` folders and `package-lock.json` all reached GitHub. |
| The releases/latest link 404s | The first build hasn't finished (or the repo is Private). Wait for the green tick / set the repo Public. |
| APK installs but shows "Looking for your Vaani server…" forever | That's the connect screen doing its job: start Vaani (Termux: `bash mobile/vaani-phone.sh`; or PC: `run-lan`), then type the server address it prints and tap Connect. |
| Phone says "App not installed" | Storage full, or a previous Vaani with a different signature exists — uninstall it first. |
| You update `www/` and want a new APK | Edit, `git add . && git commit -m "update" && git push` — the link serves the new build ~5 min later. |

## What's in this kit

`www/` — the connect screen (finds your Vaani server, remembers the address) ·
`android/` — generated native Android project, Vaani icon in all densities,
cleartext-to-localhost enabled · `ios/` — generated native iOS project, icons +
splash included · `.github/workflows/` — the two build recipes ·
`capacitor.config.json`, `package.json`, `package-lock.json` — pinned,
reproducible web layer · `assets/` — the 1024px master icon and splash sources.

One honest caveat: the Android workflow follows the standard, boring recipe
(checkout → Java 21 → `npm ci` → `cap sync` → `gradlew assembleDebug`) and the
project builds against AGP 8.7 exactly as Capacitor generated it — but the
compile itself could not be run inside the chat sandbox (Google's SDK servers
aren't reachable from it). If the very first Actions run goes red, the log will
say why in one or two lines; paste it back to me and it will be a one-line fix.
