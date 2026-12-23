# Privacy

aiVoiceTools runs on your own computer. It has no account, no sign-in, no ads, no analytics and no
usage reports. Nothing you type, open, record or make is sent anywhere by the app, except the call
audio, chat messages and recordings you choose to share in a call (see [Calls](#calls)) and a
LiveStream you switch on.

## What stays on your computer

- The text you speak, the subtitle and text files you open, and the WAV and MP3 files you save.
- Your voices: designed voices, cloned voices and the clips they are made from.
- Audio you transcribe, and what the microphone hears while **Record** (called LiveChat before
  0.3.5) is on.
- Settings, the downloaded models and the log file (`aivoicetools.log`), all in the app's own
  folders (see [Where things are kept](README.md#where-things-are-kept)).

## What goes over the internet

- **Hugging Face:** the app downloads the voice, transcription, speech detection and voice
  isolation models from [Hugging Face](https://huggingface.co), checks whether a model you have has
  a newer revision, and reads the list of models in Settings. These requests ask only for model
  files and lists. Like any download, Hugging Face sees your computer's internet address and that
  the request came from aiVoiceTools. Their own [privacy policy](https://huggingface.co/privacy)
  covers what they do with that.
- **Calls:** only while you host or join a call (see below).
- **LiveStream:** only when you switch it on while hosting a call, the app sends the call's mixed
  sound (your voice and everyone you hear) as MP3 to the Icecast server address you typed, with
  the username and password you gave it. That server is yours or one you rent; it is not ours, and
  whoever runs it can hear and keep the stream. The connection is plain HTTP (not encrypted), so
  use it only with a server you trust. The password stays in a file in the app's folder, readable
  by your user only, and is never written to the log.
- **Links you click:** the Donate heart and QR code open PayPal, and the links in Settings open this
  repository on GitHub, in your browser. The app itself sends nothing to either.

Once the models you use are downloaded, the app works with no internet connection, apart from
calls and LiveStream.

## Calls

Calls go straight between the computers in the call. There is no call server of ours in between,
and we never see or keep the audio.

- **Hosting:** when you turn on **Host** (or, as a guest, **Wait for host**), the app asks your
  router to open a UDP port (7171, or a random one when 7171 is in use; by UPnP, then PCP, then
  NAT-PMP) unless you set your own port in Settings, and asks public STUN servers
  (`stun.l.google.com` and `stun.cloudflare.com`) for this computer's Internet address. The STUN
  servers see your Internet address and nothing else. The port closes when Host (or Wait for
  host) turns off, when the call ends, or when the app quits.
- **Who can join:** only someone who has the address you sent them, including its one-time code.
  A new code is made each time Host turns on.
- **Encryption:** call audio, names and recordings travel encrypted (QUIC with TLS), and both ends
  prove they hold the same one-time code before anything else is sent.
- **What the others get:** the people in the call hear your microphone, see the name you typed and
  see the chat messages you send. When the host records, the chat is saved with the take.
  When the host records a call, each guest's own recording of their microphone is sent to the
  host when the recording stops, and the host's computer keeps everyone's recordings and
  subtitles.

## The microphone

The microphone is used only while **Record** is on or while you are in a call, and only for the
device you chose (Record can also listen to the computer's own sound, when you pick **System
sound**). What it hears is turned into text on your computer, and that text and any recording
stay on your computer (apart from call audio, above). Your system asks your permission the first time.

## Audio devices

On the Mac, and on Windows where Windows allows it, the app installs its own audio devices (aiVT App Feed, App Mix, Browser
Feed, Browser Mix and Full Mix) so other apps can join a call. They carry sound only between apps
on this computer and send nothing anywhere. See [Calls](README.md#calls) for how to remove them.

## The local API and web page

When the Local API is on, it listens on `127.0.0.1` only, so only programs on the same computer can
reach it. Other computers on your network and web pages from other sites cannot use it.

## Windows speech voices

On Windows, if you turn on **Windows speech voices** (API tab, off by default), programs that read
aloud with Windows speech voices can use the app's voices. A small part of the app, loaded into
that program, sends the text to the Local API on this computer (`127.0.0.1`) and plays back the
speech; nothing leaves the computer. It keeps the voice list and the API port in the Windows
registry, and it may start the app when the program speaks while the app is closed.

## Files you share

An exported `.aivoice` file carries the voice and some facts about where it was made (the app
version, model, engine and the type of computer). It goes only where you send it.

## Changes

If a later version changes any of this, this page will say so with that release. This page was
updated for 0.6.7, which adds two more models downloaded from Hugging Face only when you pick them: Supertonic 3 (CPU Only, only after you accept its license) and Parakeet 0.6B v3 for speech to text (0.6.4 added the Windows speech voices, 0.5.13 added LiveStream, 0.5.8 added the call chat and Wait for host; 0.5.0 was
the first release here with calls, the audio devices and the links above).

Questions: open an issue on this repository.
