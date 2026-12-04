# CadCraft for Android (arm64-v8a)

An unofficial Android port of **[CadCraft](https://github.com/storytold/cadcraft)** — the real engine
and egui interface, packaged as a NativeActivity APK for sideloading on arm64 devices.

| | |
|---|---|
| Upstream project | [`storytold/cadcraft`](https://github.com/storytold/cadcraft) — Apache-2.0 OR MIT |
| Pinned commit | `8c0f7658a3cadea9c9b303bd1cc80b5108328bc6` (upstream version `0.21.0`) |
| Android package | `ai.storyteller.cadcraft` |
| Published APK | `cadcraft-0.21.0-arm64-v8a-20261202.apk` — 25.1 MiB, arm64-v8a, signed (2026-12-02) |
| APK sha256 | `70c065a2858307dcb83df1ad9dd94e12471710cb1c427dd38dba4f72141097ee` |
| Upstream files changed | 2 files — see [`patches/`](patches/) |
| New port crate | `apps/cadcraft-android/` — 1,206 lines of Rust plus resources |

## What this repository is

This is **not a fork** of CadCraft. It holds only the Android layer, so it stays small, readable,
and obviously separable from upstream:

```
apps/cadcraft-android/     the new shell crate — copy it into your checkout of upstream
patches/                the diff against upstream — apply it after checking out the pin
docs/PORT-NOTES.md      what was changed and why, fix by fix, with how each one was checked
scripts/                cross-compile environment, build and verify scripts (from shared-android-port)
CHANGELOG.md            what is in the published APK
```

The Android layer is not a reimplementation. It is a shell crate that fills the same `Services`
struct the desktop and web shells fill, so the real engine and the real egui UI run unchanged.

## Build it

Prerequisites: Rust (rustup) with the `aarch64-linux-android` target, Android SDK + NDK r27, a
JDK 21, and `cargo install cargo-apk`.

```bash
git clone https://github.com/storytold/cadcraft.git
cd cadcraft
git fetch --depth 1 origin 7526dc62c14e71b3c8d46e73bbf1fa29ef506af1
git checkout FETCH_HEAD                        # the exact commit this port targets
git apply -3 /path/to/0001-cadcraft-android-port.patch
cp -r /path/to/cadcraft-android apps/             # the shell crate from this repository

# any keystore of your own signs an installable APK; a throwaway test key is fine for sideloading
keytool -genkeypair -keystore ks.jks -alias cadcraft -keyalg RSA -keysize 2048 -validity 10000 \
        -storepass android -keypass android -dname "CN=Local Test, O=Local, C=US"
export CARGO_APK_RELEASE_KEYSTORE="$PWD/ks.jks" CARGO_APK_RELEASE_KEYSTORE_PASSWORD=android
cargo apk build --release -p cadcraft-android
```

`scripts/android-env.sh` is the cross-compile environment this port was built with (the NDK linker
and the C compiler the native dependencies need), `scripts/build-apk.sh` wraps the build, and
`scripts/verify-apk.sh` checks the artifact: `aapt2 dump badging`, `apksigner verify`, and `llvm-nm`
on the `.so` inside the APK.

## Install

```bash
adb install -r cadcraft-0.21.0-arm64-v8a-20261202.apk
```
or copy the APK to the device and open it (installing from unknown sources must be allowed).

On first run, grant **Settings ▸ Apps ▸ CadCraft ▸ Special access ▸ All files access** if you want
the in-app picker to reach files outside the app's own folders. Without it, Android 10+ refuses a
`read_dir` of shared storage by path, and the picker can only offer the app's own directory.

## Verification status

Everything below was checked on the machine this port was published from, in November 2026.
A tick means the check was *run*, not inferred; the wording says how far it goes.

| Claim | How it was checked | Result |
|---|---|---|
| `patches/…patch` applies to a clean checkout of the pin | fresh `git init` + `git fetch --depth 1 origin 7526dc62c14e71b3c8d46e73bbf1fa29ef506af1` + `git apply --check` | ✅ applies cleanly |
| The assembled tree equals the tree the APK was built from | file-by-file SHA-256 (line endings normalised) over every patched file and every file of the port crate | ✅ 20 files identical, none differing |
| The port crate compiles for Android | `cargo check -p cadcraft-android --target aarch64-linux-android`, run in a tree assembled from scratch (fresh `git fetch` of the pin, patch applied, port crate copied in) | ✅ exit 0 (host `cargo check -p cadcraft` stays green after the shared-crate patch) |
| Modifier-key synthesis (Ctrl / Shift / Alt) | `cargo test -p cadcraft-android` (host, pure logic) | ✅ 14/14 pass, including the cross-frame Shift case that *is* the bug |
| The port crate's own tests | `cargo test -p cadcraft-android` in the freshly assembled tree | ✅ 14/14 pass |
| APK is signed and is the right artifact | `apksigner verify --verbose`, `aapt2 dump badging`, sha256 | ✅ v2/v3 signatures true, `native-code: 'arm64-v8a'`, package `ai.storyteller.cadcraft` |
| Behaviour on real hardware | hand-testing on the porter's arm64 tablet | ⚠️ the fixes below were found and driven by that testing; each published binary is not individually re-verified here |

**Before trusting the APK:** the source side is verified as listed above; runtime behaviour only as far
as [`docs/PORT-NOTES.md`](docs/PORT-NOTES.md) says per fix, plus the tablet testing that produced those
fixes. There is no automated device test in this repository.

## Known gaps

- **Runtime verification is hand-testing only.** No automated device test exists here; see
  *Verification status* above for exactly what was and was not checked.
- **No second window.** CadCraft has no *New Window* command on Android; one document at a time per
  Activity.
- **The system clipboard is text only.** Copy/Paste crossed the app boundary for text;
  pictures and HTML on the clipboard are still out of reach (`ClipData` carries them, but this
  port does not negotiate those formats yet).
- **All files access is a manual grant.** Until it is given, the picker offers only the app's own
  directory — by design, and it says so on the locked root.
- **Android 16 ignores the status-bar opt-out.** Variant A of the theme is Android 15 only; the
  proper fix is a JNI `setOnApplyWindowInsetsListener` plus an egui top spacer, which is not
  implemented here.
- **A system font is only as good as `/system/fonts`.** If a device keeps a family out of there, the
  app cannot see it; the *Fonts* folder under `Android/media/…` is the way round that.


## The rest of this set

Every port in this set is built from the same patched upstream tree and published by
[@physicistlk](https://github.com/physicistlk). Each link goes to that port's latest
release, which carries the signed `arm64-v8a` APK:

- [deckcraft-android](https://github.com/physicistlk/deckcraft-android/releases/latest) — DeckCraft 0.20.0
- [gridcraft-android](https://github.com/physicistlk/gridcraft-android/releases/latest) — GridCraft 0.20.0
- [lightcraft-android](https://github.com/physicistlk/lightcraft-android/releases/latest) — LightCraft 0.22.0
- [pdfcraft-android](https://github.com/physicistlk/pdfcraft-android/releases/latest) — PdfCraft 0.23.2
- [photocraft-android](https://github.com/physicistlk/photocraft-android/releases/latest) — PhotoCraft 0.23.1
- [vectorcraft-android](https://github.com/physicistlk/vectorcraft-android/releases/latest) — VectorCraft 0.25.1
- [wordcraft-android](https://github.com/physicistlk/wordcraft-android/releases/latest) — WordCraft 0.20.0

## Credits and licence

CadCraft is © its authors at [`storytold/cadcraft`](https://github.com/storytold/cadcraft) and is
dual-licensed Apache-2.0 / MIT; both licence texts are kept here. The Android layer in this
repository is an unofficial modification by [@kanaaka](https://github.com/kanaaka), carrying the
same licence. Not affiliated with or endorsed by the upstream project. See
[`ATTRIBUTION.md`](ATTRIBUTION.md).


## Android 16 build (physicistlk fork)

This fork carries the Android 16 port (arm64-v8a, 16 KB page-aligned) plus the
tablet-compatibility milestones (system clipboard, open-with/share intents, flush on
suspend, back-gesture closes dialog, trackpad wheel + pen hover, stylus pressure for
CadCraft, CadCraft crash-recovery autosave).

A signed APK for the current state is attached to the
[v2026.10.30 release](https://github.com/physicistlk/cadcraft-android/releases/tag/v2026.10.30).

See the upstream `kanaaka` repository for the full port notes and verification details.
