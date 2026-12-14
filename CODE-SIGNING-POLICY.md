# Code signing policy

This page says how aiVoiceTools builds are signed and how to check that a download is the one we
published.

## Who builds and publishes

aiVoiceTools is made by Take Two Partners, LLC. Every build is made from our own source on our own
computers and uploaded by us to this repository's [Releases](../../releases). Builds published
anywhere else are not ours.

## How each build is signed

| Build | Signature |
|---|---|
| Mac (`.dmg`) | `aiVoiceTools.app` and the aiVoiceTools audio plug-in inside it are signed with an Apple Developer ID certificate, with the hardened runtime, and the app is notarized by Apple (since 0.5.10; earlier releases were signed ad hoc). |
| Windows (`.zip` holding the `.msi` installer) | Not signed. Windows may show "Windows protected your PC" or "Unknown publisher" the first time; choose **More info**, then **Run anyway**. |
| Linux (`.deb`) | Not signed. Install it with `sudo apt install ./<file>.deb`. |

To see the signature on a Mac after installing:

```
codesign -dv --verbose=2 /Applications/aiVoiceTools.app
```

If we start signing the Windows or Linux builds, this page will say so from that release on.

## Checking a download

Each release has a `SHA256SUMS` file listing the SHA-256 checksum of every build in it. Compare it
with the checksum of the file you downloaded:

- Mac and Linux: `shasum -a 256 <file>` (or `sha256sum <file>` on Linux)
- Windows (PowerShell): `Get-FileHash <file> -Algorithm SHA256`

If the checksum does not match the one in `SHA256SUMS`, do not run the file.

## What the builds contain

The builds hold aiVoiceTools and the open source software listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md), and nothing else. They do not install other
programs, browser extensions or services, and they do not change system settings beyond what an
install normally does, with these exceptions, all part of aiVoiceTools:

- **Audio devices (Mac and Windows):** the app installs its own audio devices so other apps can
  join a call: an audio plug-in (`aiVoiceToolsDevices.driver`) on the Mac, and an audio driver on
  Windows, which the MSI offers as the option **App audio driver**. The app asks for your password
  or administrator approval first. See [Calls](README.md#calls) for how to remove them.
- **Windows Firewall:** the MSI adds a rule, "aiVoiceTools calls", so calls can reach the app.
- **Windows speech voices (Windows, off by default):** the MSI carries two small DLLs
  (`sapi\x64\aivoicetools_sapi.dll` and `sapi\x86\aivoicetools_sapi.dll`, the option **Windows
  speech voices**). Only when you turn the setting on (API tab) does the app register them with
  `regsvr32`, after an administrator prompt, so programs that use Windows SAPI 5 voices can list
  the app's voices; turning it off unregisters them. Like the rest of the Windows build they are
  not signed. See [Windows speech voices (SAPI)](README.md#windows-speech-voices-sapi).

The Windows audio driver is not signed by Microsoft yet, so Windows loads it only on a computer in
test mode; on other computers aiVoiceTools says so in Settings instead of installing it.

## Reporting a problem

If you find a build that looks tampered with or a checksum that does not match, open an issue on
this repository.
