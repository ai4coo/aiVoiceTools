# aiVoiceTools

Turns text into natural speech on your computer with the Breeze-TTS-2 and MOSS-TTS-Local voice
models (or Supertonic 3 on a computer without a GPU), writes speech down as text, and hosts or joins voice calls. Everything runs on this
computer: no account, no upload. Type or paste text, open a subtitle file, or let another app ask
for speech, then play it at once, save it as a WAV or MP3 file (or both), or both play and save.

Runs on a Mac with Apple Silicon (M1 or later) and macOS 14 or later, on 64-bit Windows, and on
64-bit Linux (a .deb package for Debian and Ubuntu).

<!-- toc -->
**Contents**

- [Install](#install)
  - [Pre-release limitation: Windows with Secure Boot on](#pre-release-limitation-windows-with-secure-boot-on)
- [First run: the voice model](#first-run-the-voice-model)
  - [Supertonic 3 (CPU Only, no GPU needed)](#supertonic-3-cpu-only-no-gpu-needed)
- [The window](#the-window)
- [Speaking text](#speaking-text)
  - [Fixed length (MOSS-TTS)](#fixed-length-moss-tts)
- [Voices](#voices)
  - [Exporting and importing voices](#exporting-and-importing-voices)
  - [Asking for a pace in the description](#asking-for-a-pace-in-the-description)
- [Several voices in one text](#several-voices-in-one-text)
- [Pace and pauses](#pace-and-pauses)
- [Speaking subtitles](#speaking-subtitles)
- [Transcribing speech](#transcribing-speech)
  - [Record: the microphone, live](#record-the-microphone-live)
  - [Record: saving and speaking](#record-saving-and-speaking)
- [Calls](#calls)
- [Audiobooks](#audiobooks)
- [Settings](#settings)
- [Speaking a text file](#speaking-a-text-file)
- [Saved files](#saved-files)
- [The web page](#the-web-page)
- [Where things are kept](#where-things-are-kept)
- [Advanced topics](#advanced-topics)
  - [Voice file formats](#voice-file-formats)
  - [Text restrictions](#text-restrictions)
  - [Local API for other apps](#local-api-for-other-apps)
  - [MCP server and ElevenLabs-compatible API](#mcp-server-and-elevenlabs-compatible-api)
  - [Windows speech voices (SAPI)](#windows-speech-voices-sapi)
  - [Keys for the local API](#keys-for-the-local-api)
  - [MOSS-TTS-Local 1.5 and the move from MOSS-TTS 1.5](#moss-tts-local-15-and-the-move-from-moss-tts-15)
  - [Model speed on a Mac](#model-speed-on-a-mac)
  - [MOSS-TTS-Local speed on each GPU](#moss-tts-local-speed-on-each-gpu)
  - [GPU details and the log](#gpu-details-and-the-log)
  - [Running a second copy](#running-a-second-copy)
  - [LiveStream to an Icecast server](#livestream-to-an-icecast-server)
  - [M4B on Linux needs ffmpeg](#m4b-on-linux-needs-ffmpeg)
  - [Cohere Transcribe 2 models](#cohere-transcribe-2-models)
  - [Parakeet model](#parakeet-model)
- [Future features](#future-features)
- [Model licenses](#model-licenses)
- [License](#license)
- [Credits](#credits)
<!-- /toc -->

## Install

Each release has five files (and `SHA256SUMS`, their SHA-256 checksums):

| Computer | File |
| --- | --- |
| Mac (Apple silicon) | `aiVoiceTools-<version>-build-<n>.dmg` |
| Windows, any recent graphics card | `aiVoiceTools-Setup-<version>-vulkan-win-x64.zip` |
| Windows, NVIDIA graphics card | `aiVoiceTools-Setup-<version>-cuda-win-x64.zip` |
| Linux, any recent graphics card | `aivoicetools-vulkan_<version>_amd64.deb` |
| Linux, NVIDIA graphics card | `aivoicetools-cuda_<version>_amd64.deb` |

**Vulkan or CUDA?** Vulkan works with any recent graphics card (AMD, Intel or NVIDIA) and on the CPU
without one. CUDA is for NVIDIA graphics cards only, and needs the NVIDIA driver installed: it does
not start without it.

**Mac:** open `aiVoiceTools-<version>-build-<n>.dmg` and drag **aiVoiceTools** into **Applications**. The app
is signed with a Developer ID and notarized by Apple, so it opens like any other app.

**Windows:** unzip `aiVoiceTools-Setup-<version>-vulkan-win-x64.zip` (any recent graphics card) or
`aiVoiceTools-Setup-<version>-cuda-win-x64.zip` (an NVIDIA graphics card), run the MSI inside and
approve the administrator prompt. It installs for all users and adds Start menu and desktop
shortcuts and the firewall rule calls need. Installing one build replaces the other.

**Linux** (x86_64, glibc 2.43 or newer): install the
package with apt, which also installs the libraries it needs. Any recent graphics card:

```
cd ~/Downloads; sudo apt install ./aivoicetools-vulkan_<version>_amd64.deb
```

An NVIDIA graphics card (needs NVIDIA's driver; the package carries the CUDA libraries it uses):

```
cd ~/Downloads; sudo apt install ./aivoicetools-cuda_<version>_amd64.deb
```

Installing one package replaces the other.

**Audio devices for App Input and Browser Input (Mac and Windows):** the first time aiVoiceTools
starts (after its license is accepted) it installs its own audio devices, **aiVT App Feed**, **aiVT
App Mix**, **aiVT Browser Feed**, **aiVT Browser Mix** and **aiVT Full Mix**, so other apps can join a
call (see [Calls](#calls)). The Mac asks for your password once;
Windows asks for administrator approval. On every later start the app compares the installed
devices with the copy it carries and updates them only when they differ, so most updates ask for
nothing. **App audio driver** in Settings, Call installs or removes them by hand. There is no
separate driver installer: the DMG's app and the Windows MSI carry them. The MSI has them
as the option **App audio driver** on its features page, on by default; leave it out on a computer
with Secure Boot on (see [Pre-release limitation: Windows with Secure Boot on](#pre-release-limitation-windows-with-secure-boot-on)), and run the installer again
(Change) to add it later. On Linux nothing is installed: the app makes the devices itself
through PipeWire while App Input or Browser Input is on.

### Pre-release limitation: Windows with Secure Boot on

**This applies to pre-release builds only.** In pre-releases the Windows app audio driver is
test-signed, and Windows does not load a test-signed driver while Secure Boot is on. A driver
signed by Microsoft is planned before the release, and then this limitation goes away.

On a Windows computer with Secure Boot on, a pre-release loses only **App Input** and **Browser
Input** (other apps joining a call through the aiVT devices). Everything else works: speaking,
transcribing, recording, and calls with the host, guests and the Local guest. The app does not try
to install the driver there. Where App Input and Browser Input would be, the Call tab says
**Unavailable: Secure Boot is on**, with no Install devices button, and Settings, Call says the same
on the **App audio driver** row. If Secure Boot is off but Windows test signing is off, the message
says **Unavailable: Windows test signing is off** instead.

Only one aiVoiceTools runs at a time. Opening it again (from Applications, from a mounted DMG, or
the program itself) brings the open window to the front instead of starting a second copy.

## First run: the voice model

A new install speaks with Breeze-TTS-2, using its 8-bit GGUF file from
[HoppouAI](https://huggingface.co/HoppouAI/Breeze-TTS-2.cpp) (Standard, 3.6 GB): a small download
of decent quality. A computer with no GPU at all starts with
[Supertonic 3](#supertonic-3-cpu-only-no-gpu-needed) instead. Either one downloads only once you
accept that model's license (see [Model licenses](#model-licenses)). Afterward, **Settings >
Model** picks any other Breeze size, and **Settings > Model > Engine Choice** switches to
MOSS-TTS-Local 1.5 or Supertonic 3 (CPU Only). An install that already has settings keeps the
engine and size it speaks with.

[Breeze-TTS-2 by BreezeBlue](https://huggingface.co/BreezeBlue/Breeze-TTS-2) is a separate
download, under its own non-commercial license (see [Model licenses](#model-licenses)).
When Breeze-TTS-2 is the family in use, the app shows that license; **Accept and download** fetches
the first model: the 8-bit file on a new install. An install from before 0.5.13 that turns to
Breeze-TTS-2 for the first time starts as follows. A Mac with Apple silicon starts with the MLX HQ16-bit model
([mlx-community/Breeze-TTS-2-mlx](https://huggingface.co/mlx-community/Breeze-TTS-2-mlx)), which
runs as HQ8-bit (see below), or with its 8-bit copy with less than 16 GB of memory. Other computers
start with a GGUF model: Full precision (HQ16-bit, 6.3 GB), or Standard (3.6 GB) with less than
16 GB, and on the CPU Standard, or Compact with less than 16 GB. The bar shows how far it has got, and if you quit, the download carries
on where it stopped next time. Until the model is present, Generate, Try it and the
local API make no sound and say "Model not downloaded" while the download runs, or "Model
missing" when none is running. If an MLX model cannot start on your computer and a GGUF model is already
downloaded, the app says "Unable to use MLX, switching to Standard engine" and speaks with that one for that run. If there is
none, the app and the local API say why and make no speech.

In **Settings > Model**, a model from a publisher other than HoppouAI, mlx-community or BreezeBlue
asks before it downloads. The app's license and the notices of everything built into it are in
`aiVoiceTools.app/Contents/Resources`.

Models, in **Settings** (the sliders button at the top right) under Model (each can be downloaded, used or deleted there). To
switch models, first click **Download**, then click **Use** when it has finished: downloading
alone does not change the model in use.

| Model | Size | Notes |
| --- | --- | --- |
| Full precision (HQ16-bit) | 6.3 GB | The default; the original quality, run as HQ8-bit. |
| Standard (8-bit) | 3.6 GB | Close to the original quality at about half the size. |
| Compact (4-bit) | 2.5 GB | The smallest; for Macs with less memory. |

**HQ8-bit**: Enhanced 8-bit created in app from 16-bit models (Settings > Model, on by default). The
model's depth decoder is loaded in 8-bit while the rest stays 16-bit. It sounds about like the
original 16-bit, runs a little faster and needs about 0.7 GB less memory; turn it off for the 16-bit
model as published. The switch adds an **HQ8-bit** row at the top of the model list, made here
from the 16-bit file (source "aiVoiceTools Gen"); its **Use** loads that, and the 16-bit row's
**Use** loads the 16-bit file as published. Settings from an earlier version keep their
model and load it as before.

The list is read live from Hugging Face the first time Settings > Model is opened while the app
runs, and with **Refresh**: every Breeze-TTS-2 GGUF file of [HoppouAI/Breeze-TTS-2.cpp](https://huggingface.co/HoppouAI/Breeze-TTS-2.cpp)
whose header says it is a Breeze-TTS-2 model, such as 6-bit (3.1 GB), each pinned to the
repository's current revision, and on a Mac with Apple silicon every copy converted for MLX
(repositories tagged `breeze_tts` and `mlx`). Experimental files (`-dd2`, `-dd4`) are not offered.
When Hugging Face cannot be reached the app shows the list from last time, or the three models
above and the MLX default.
Each download is checked against its published SHA-256, where the hub gives one, before it is used.

### Supertonic 3 (CPU Only, no GPU needed)

[Supertonic 3](https://huggingface.co/Supertone/supertonic-3) by Supertone is a small model (about
400 MB) that runs on the CPU alone, faster than real time, and reads 31 languages. It speaks only
with its 10 built-in voices (Female 1-5, Male 1-5) and cannot clone voices or use saved voices.
It is labeled **Supertonic 3 (CPU Only)** in Engine Choice, so it is not picked by accident on a
computer with a GPU, where Breeze-TTS-2 and MOSS-TTS-Local sound better.

While it is the engine, every place that offers voices offers only its 10:

- **Speak:** the Voice card shows **Voice** (with **Try it**) and **Language** in place of Voice
  source, Preset, Description, Seed and Save as voice. Fixed length and the Advanced rows
  (Strictness, Max length) are hidden, since they do nothing for it; Speed works as with the other
  engines.
- **Several voices in one text:** `[voice1=Female 2]` at the start, then `[voice1]`, switches
  between built-in voices. A seed, a description or a saved voice in a definition is refused with
  a message that says so. Sound tags such as `[sigh]` or `(laugh)` are left out, not read aloud.
- **Subtitles:** each speaker in the Speakers table gets **Auto** (a female or male built-in voice
  by the speaker's gender, the same one every time) or a built-in voice picked by hand.
- **Voices:** the tab lists the 10 voices with **Try it** and **Use**. Cloning, voice design and
  saved voices come back with Breeze-TTS-2 or MOSS-TTS-Local; your saved voices are kept.
- **Audiobook:** **Voice** picks the built-in voice the book is read in.
- **Record (Transcribe tab):** **Speak** says each phrase in a built-in voice.
- **Help** describes only what Supertonic 3 does; **Settings** hides Engine threads, GPU and the
  MOSS-TTS **Advanced (Danger)** rows, which do nothing for it.
- **MCP agents:** `tools/list` leaves out `design_voice` and `save_voice`, and `speak` takes no
  `instruction` or `seed`.
- **Local API:** `voice` names a built-in voice (`Female 2` or `F2`); `instruction`, `ref_audio_path`
  and `ref_text` are refused with 400, and `seed`, `cfg_scale` and `max_frames` are ignored.
  `GET /v1/voices` lists the 10 voices. A request's `language` picks the language it reads.

It is never part of the app and never downloads by itself. When Supertonic 3 is the engine, the
app shows its license first: **Accept and download** fetches Supertone's own files from Hugging
Face (pinned to one revision, the model files checked against their SHA-256), **Use Breeze-TTS-2
instead** switches engines and downloads nothing, and **Not now** leaves it for later. Its license
has rules for what you make with it; see [Model licenses](#model-licenses). The engine is our own,
written for aiVoiceTools in Rust from the published model files; on the same text and voice its
audio matches Supertone's reference output.

## The window

![The Speak tab](docs/screenshots/speak.png)

The tabs along the top are **Speak**, **Voices**, **Transcribe**, **API** and **Call**. The
sliders button at the top right, beside the Donate heart, opens **Settings**; press it again
to close Settings and go back to the tab you were on.

Every tab is laid out the same way. Options sit in cards with a small gray heading (Voice,
Delivery, Output, and so on), and each option is one row: its switch on the left, its name, a
short gray line on what it does, and its control on the right. An option that only matters while
another is on sits indented under it and is hidden while that one is off; for example **Output**
and **Listen while speaking** under **Speak** on the Transcribe tab, or **Merged Mono** under
**Multi Master** on the Call tab. Options most people never change are under **Advanced**, closed
until you open it. Each setting is in one place only.

## Speaking text

1. Choose **Text**, then type or paste.
2. Pick a voice in the **Voice** card, a **Speed** (0.5x to 2x; the pitch stays the same) in
   **Delivery**, and what happens **After making it** in the **Output** card: **Play**, **Save**,
   or **Both**. Pick **WAV**, **MP3** or **Both** in **Format**, just under it, for the saved files.
3. Click **Play** (it reads **Save** or **Play + Save** to match) in the bottom bar. **Stop**
   ends it at once.

While it plays, the bar works as a level meter. Speech starts playing before the whole text is
done: the app first gathers enough audio that playback does not run dry. That is a few seconds on
a fast computer. On one slower than real time it can be up to two minutes of audio, and the
status line says "GPU not fast enough for real time - please wait for buffer" and when sound
will start; a text too long for that pauses to gather more.

A long text is spoken in pieces, and the model makes each piece on its own, so one piece can come
out louder or softer than the one before. The app evens them out: each piece is turned up or down
to the median speech level of the pieces before it (pauses do not count), by at most 8 dB and
never past -1 dBFS, so pieces end up within about 2 dB of each other. The first piece sets the
level. A saved file is leveled piece by piece as a whole. While it plays, each piece after the
first holds back its first second of speech to set its level; the piece before is still playing
then.

MOSS-TTS sometimes ends a piece with a short stray sound after the last word, a fraction of a
second after a pause (heard as a stray "but"). When a piece ends with at most 0.2 s of sound
after at least 0.3 s of quiet, and that sound is still loud when the piece stops (a real last
word fades out), the piece ends in the pause instead. Every MOSS piece ends with a 10 ms fade, so
none stops mid-sound. Breeze-TTS-2 does not do this, so its pieces are left as they are.

**Strictness**, under **Advanced** at the bottom of the Speak tab, is how closely the voice
follows the text and the voice description. 1.0 (the default) is the fastest; higher values are
stricter but take about twice as long. **Max length** is there too: on **auto** the model decides
how long each piece may run.

Before text goes to a voice model, the app leaves out what reads badly, such as emoji and odd
symbols, and the status line says how many characters were not read. The full rules are under
[Text restrictions](#text-restrictions).

### Fixed length (MOSS-TTS)

**Fixed length** reads typed text to fill a set number of seconds, for a spot of an exact length
such as a 30 second promo. Turn it on and enter the seconds (1 to 600) on the same row. MOSS-TTS
is told how long the speech should be and paces its reading to fit, so the words are not sped up
or slowed down afterwards. A long text is spoken in pieces, and each piece gets its share of the
time.

- **Text that fits:** the speech fills the time, ending on a natural last word. The model follows
  the length closely but not to the frame, so a saved take that comes out up to 5% long is sped
  up evenly (the pitch stays) to end exactly on the length. Played as it is made, it can end a
  fraction of a second past the length, since what is heard cannot be sped up afterwards.
- **Text too short for the time:** the reading slows down only so far (about a third slower than
  usual), then ends naturally, and silence fills the rest of the time. The model is never asked to
  stretch a short text into babble or to add words. When most of the time would be silence, the
  note says so.
- **Text too long for the time:** the reading speeds up only so far (about a sixth faster than
  usual). Before you click Generate, the row shows the text's natural length and an orange note
  says the text is too long; the speech then runs over the time, and nothing is cut.

The status line says how long the speech was and how much silence followed it, or by how much it
ran over. **Speed** is grayed while Fixed length is on, since the length sets the pace. Each piece
also gets room past its share of the time, above **Max length** if needed, so the last words are
never cut.

Fixed length works with MOSS-TTS only. With Breeze-TTS-2, or for subtitles (which keep their own
timing), the row is grayed out, and hovering over it says why. The local API takes it per request
as `target_seconds` (see [Local API for other apps](#local-api-for-other-apps)).

## Voices

On the **Speak** tab, **Voice source** is either:

- **Voice design**: pick a preset or describe the voice in your own words, and choose a **Seed**.
  If MOSS speaks with a man's voice where you wanted a woman's, put "Female" first in the
  description, for example "Female, warm, calm narrator.".
  The **Description** box is several lines tall, so a long description stays readable.
  Changing the description may not change the voice the way you want: how much a model follows
  it depends on the model.
  The same seed, text and description give the same voice. **Random** picks a random seed;
  **Save as voice** saves the voice **▶ Try it** plays as a saved voice: the voice reads a short script
  that holds every sound of English (about 11 s), and that reading is saved the way an imported
  clip is, as a clone. From then on the voice no longer depends on the seed: it sounds the same
  with any text, on any engine or size, and the green light on the bottom bar is on while it is
  saved. While you design, every text in the description and seed follows the take Try it plays,
  so the voice Try it plays is the voice of any words.
  Designed voices kept before 0.2.78 are saved the same way, once, by themselves: each the first
  time the model it was kept with loads (the status line says how many). They then leave the
  list of designed voices and appear as saved voices of the same name; nothing is deleted.
- **Saved voice**: speak with a voice from the Voices tab, exactly as it was saved. A voice made
  from a seed always uses that seed, a cloned voice always the same one, and the description, seed
  and strictness in Voice design are not applied. Designed voices are in the same list, marked (designed): choosing one speaks
  with its own description, seed and strictness and leaves Voice design as it is. **▶ Try it** beside the menu,
  and beside the Saved voices menu on the Voices tab, plays a short line in that voice (click again to stop).

![The Voices tab](docs/screenshots/voices.png)

The **Voices** tab has three cards, in this order: **Saved voices**, **Clone from a clip** and
**Find a voice by seed**.

**Find a voice by seed**, last on the Voices tab, speaks one sentence with several
seeds (up to 10) and its own description, so you can hear the voices side by side. **Save** saves a take you like as a voice, named after the
preset (or the description's first words) and its seed, such as `Warm-woman-seed-1`; it is then
under Saved voice and in the Saved voices card at the top, and its row leaves the list. Save on a long take saves the voice of its first
part (about 450 characters), and the status line says so.

**Clone from a clip** is where cloned voices are made: choose a reference clip (WAV, MP3, FLAC or Ogg, of
any length), type exactly what is said in it, and give it a name. Its dead air goes first: the silence before the
first sound and after the last, and any pause over a second is shortened to one. Then only the first
30 s of what is left are used, ending at a pause where it finds one, and the app says so ("Using
28 s of speech from a 4:12 clip (dead air removed)"): type only what is said in that part, which
**Play clip** plays. With MOSS-TTS only the first 20 s are used. A much longer reference can make
speech stop early.

The transcript must say exactly what is heard in the part used: words beyond it teach the voice
words it never hears. The Transcript box starts with a standard script ("Hey, did you hear? The
young boy took his usual measure of thick orange juice..."), so a recording of that script needs
nothing typed. Change the words as needed; they go back to the script each time the app starts
and each time a clip is chosen. When a Transcribe model is downloaded (see Transcribe), choosing a clip
writes the words down for you: the app transcribes the part used, puts its words in the
Transcript box and ends the clip right after the last whole word, so the words and the audio stop
at the same place. Check the words, fix any mistakes, then save.
Without a Transcribe model, type the words yourself; a transcript that looks too long for the
part used is pointed out before the voice is saved. **Try it** speaks a short line
in that voice first; **Save voice** keeps it. In the Saved voices card, choose a voice in the menu
(each entry shows its seed and a warning sign where one applies), then use the buttons beside it:
**▶ Try it**, **Use**, **Export…**, **Rename** and **Delete** (Delete asks once more; the web page
has all but Export). Voice tags and
subtitle speakers can use saved voices by name. A voice made from a seed (a designed
voice, or a take kept from Find a voice by seed) shows its seed beside its name; a voice cloned from
a clip has none.

![The Saved voices menu](docs/screenshots/voices-menu.png)

### Exporting and importing voices

A voice can be taken to another computer with an `.aivoice` file. The file carries what the
voice sounds like, as clips of it speaking, and the other computer clones the voice from them,
the way Save voice clones from a clip. The clone can sound a little different from the voice it
was made from; it plays on either model family and any engine.

The file holds the voice's name, clips of it speaking with their exact words, and what made it
(the app version, model family, engine, weights and the computer it was exported on, which the
status line names when it is imported). The layout is under
[Voice file formats](#voice-file-formats).

**To export a voice**

1. Open the **Voices** tab and choose the voice in the Saved voices menu (saved and designed
   voices both export).
2. Click **Export…** beside the menu and choose where to save the file. If the model is still loading,
   the export waits for it.
3. A saved voice that keeps the clip it was saved from (every voice saved since 0.2.78) is
   written at once, with that clip. Any other voice reads the two scripts, which takes about as
   long as speaking them (longer on the CPU). **Stop export**, in Export's place, stops it, and
   nothing is written. Rename and Delete wait until it is done.
4. When the status line says "Exported…", copy the file to the other computer.

**To import a voice**

1. Open the **Voices** tab on the other computer.
2. Once the voice model has loaded, click **Import…** below Saved voices and choose one or more
   `.aivoice` files. The app clones each voice from its short clip (its 11 s reading), the one
   closest to the voice as it was made, or from the long clip when a file has no short one.
   Each takes a few seconds,
   and the status line says which clip it used. The green light on the bottom bar stays on until
   all are done.
3. Each voice is cloned with the model family that made it, when that family is on this
   computer: for a voice made with the other family, the app loads that family (MOSS-TTS at the
   voice's own size when it is downloaded), imports those voices, and then loads the model you
   had again. Your model choice in Settings does not change. When that family is not here, the
   voice is cloned with the model in use and may sound different, which the status line says;
   download that family and import it again for its own sound. A voice cloned while MOSS-TTS runs
   a smaller size than chosen (too little memory free) gets "-4bit" at the end of its name.
4. Use **Try it** on a new voice to hear it. A voice is named after its file (without
   `.aivoice`), so renaming the file renames the voice; a name already taken gets a number added.

An imported voice is always a saved voice, whatever it was exported as. A clip in the file is
used whole, since its words are exactly what it says.

### Asking for a pace in the description

Words like "speaks slowly" and "speaks quickly" change the pace. A specific number, such as a
words-per-minute figure or a length in seconds, does not reliably get you that pace. To hit an
exact length, change the speed after generating.

These tables are based on a small test, and results may vary based on the seed selected. Each is
one text at seed 1, and the two used different texts and descriptions, so compare within a table
rather than between them.

**MLX**, build 246 on a Mac, HQ8-bit, a 61-word text, with the description "A calm adult speaker."
plus the words below. Each result is the spoken length and words per minute.

| Added to the description | Strictness 1 | Strictness 4 |
|---|---|---|
| Nothing | 19.6 s, 187 | 23.1 s, 158 |
| Speaks slowly. | 24.5 s, 149 | 38.3 s, 95 |
| Speaks quickly. | 14.5 s, 253 | 13.9 s, 264 |
| Speaks at 120 words per minute. (would be 30.5 s) | 21.1 s, 174 | 20.6 s, 177 |
| Speaks at 180 words per minute. (would be 20.3 s) | 19.3 s, 190 | 21.5 s, 170 |
| Reads this text in 30 seconds. | 18.3 s, 200 | 19.5 s, 188 |

**C++ engine**, version 0.2.7 on Windows, HQ8-bit, a 71-word text, with the description "A clear,
calm adult narrator". Rewording the description with no mention of pace moved the length by up to
20%, so small differences here may not come from the pace you asked for.

| Description | Length | Words per minute |
|---|---|---|
| Baseline | 23.7 s | 181 |
| Neutral rewordings: clearly, friendly tone, warmly | 23.0, 24.7, 28.5 s | 187, 177, 153 |
| Speaks slowly | 31.8 s | 134 |
| Speaks quickly | 19.4 s | 221 |
| 120 words per minute | 23.1 s | 185 |
| 180 words per minute | 25.8 s | 170 |
| Read this in 30 seconds | 29.0 s | 149 |

## Several voices in one text

One text keeps one voice from start to finish. To use several voices, define them at the very
start and switch with tags:

```
[voice1=1234]
[voice2=Calm narrator]
[voice3= "an elderly woman with a soft voice seed 52"]
[voice1] Good morning. [voice2] And good morning to you. [voice3] Hello, both of you.
```

- `[voiceN=1234]` is a seed, spoken with the voice description from the window.
- `[voiceN=Name]` is a saved voice (see Voices) or a voice preset, by name.
- `[voiceN= "description seed N"]` is a voice description with its own seed.
- `[voiceN]` switches to that voice until the next tag. Text before the first tag uses the
  window's voice. Each voice sounds the same every time it comes back.

Definitions are not spoken. Other brackets, such as `[sigh]` or `(laugh)`, stay in the text. A
tag that is not defined, or a name with no voice, stops before any audio with a message naming the
tag and line. Tags also work in subtitle cues and in the local API's `input`.

## Pace and pauses

Change the pace of part of the text, or add a pause, with these tags:

- `[slow]` ... `[/slow]` speaks the words in between more slowly (about 0.85x).
- `[fast]` ... `[/fast]` speaks them faster (about 1.15x).
- `[pause]` adds half a second of silence; `[pause 0.5s]`, `[pause 500ms]` or `[pause 2]`
  (seconds) add that much, from 0.1 to 10 seconds.
- An ellipsis is the same as `[pause]`: `wait... no` reads "wait", half a second of silence,
  then "no". Two or more dots in a row (`..`, `...`, `....`) or `…` count as one ellipsis, with
  or without spaces around it. A `?`, `!`, closing quote or closing bracket right after it is
  read before the pause (`Really...?` is "Really?" then the pause). A single dot is never a
  pause, so decimals (`3.5`), prices (`$4.99`) and abbreviations (`Dr.`, `U.S.`) read as
  before, and so are dots between two digits (`1..5`), beside `/` or `\` (`../folder`) and
  inside square brackets.

Example:

```
Welcome back. [pause 1s] Today, [slow]listen carefully[/slow],
then [fast]we'll go through the rest quickly[/fast].
```

The tags are not spoken. The app does the work itself (the pitch is kept), so they work with
every voice model, in the Speak tab, subtitles, text files and the local API's `input`, and
together with voice tags. Speed in the window still applies on top: `[slow]` at Speed 1.2x
comes out at about 1.02x.

- A `[slow]` or `[fast]` with no closing tag lasts to the end of the text (in subtitles, to the
  end of its cue). In subtitles, open and close a pace tag in the same cue: a `[/slow]` in the
  next cue counts as a closing tag with nothing open.
- Tags cannot be put inside each other: `[slow]` ... `[fast]` before `[/slow]`, or a `[/slow]`
  with no `[slow]` before it, stops before any audio with a message saying why. So does a pause
  outside 0.1 to 10 seconds.
- In subtitles, a pause counts toward the cue's time; a cue that no longer fits is sped up or
  pushes the next cue later, as any long cue does.
- With **Fixed length** on, the tags are left out (the length sets the pace), but they are
  still checked, so a mistake in them still stops with its message. An ellipsis is then read
  as written (the model's own short pause).
- Tags are read in any case (`[Slow]`, `[PAUSE 1s]`). Other short brackets, such as `[sigh]`,
  are left for the model as before; a longer one such as `[pause for effect]` (no length in it)
  is dropped, and one with numbers in it is read as plain words.
- The app takes every pause tag it reads out of the text before the model sees it and adds the
  silence itself, so a pause is never made twice.

## Speaking subtitles

![The Speak tab, Use File](docs/screenshots/speak-file.png)

1. Choose **Use File** and click **Open** (an .srt, a .voices.txt or any .txt).
2. Pick the voice and **Output** (Play, Save or Both) as for typed text, then click **Generate**.

The voice controls (Voice source, preset, description, seed, strictness, speed) set the file's
default voice: lines with no speaker or voice tag speak in it. Speakers and `[voiceN]` tags in the
file keep their own voices (speakers as set in the Speakers table). **Timing** (below) is only for files.

When the subtitles name their speakers, each speaker gets their own voice. These forms are
recognized at the start of a cue line:

- `[John] Good morning.` (1 to 3 words starting with a capital letter)
- `JOHN: Good morning.`
- `<v John>Good morning.</v>`

The app writes a copy next to the .srt, `film.voices.txt`, with one voice definition per speaker
at the top and each speaker's name replaced by their tag (the .srt itself is never changed):

```
[voice1= "male voice named John seed 123456"]
[voice2= "female voice named Sarah seed 789012"]
1
00:02:41,000 --> 00:02:43,295
[voice1] Good morning, everyone.
2
00:02:44,000 --> 00:02:47,100
[voice2] Morning, John. Are we ready to start?
```

The **Speakers** table shows each speaker's tag and lets you change the gender, the description,
the seed, or pick a saved voice; changes are written back into that file. Opening the .srt again
opens the `.voices.txt`; **Re-create from .srt** starts it afresh. Cues with dialogue dashes but
no names keep the voice before them. **Sample** at the end of a row plays "This is a sample of
this voice." in exactly that speaker's voice, at the current speed, and for a designed voice the current strictness (click again to
stop); a second click on an unchanged row plays it at once. It is available while no job runs.

**Timing** chooses how the cues are spoken:

- **Fit to timing** (the default, to match a video): the fitting below. The file is saved as
  `<name>-fit.wav`, with its summary `<name>-fit.fit.txt`.
- **Natural**: the timecodes are ignored and the cues are read in order at the base speed, with a
  0.3 s pause between them, nothing fitted or stretched. Voice tags and speakers still apply. A file
  with no timecodes is always read this way.

With Fit to timing, each cue with a timecode starts exactly at that time and has until the next
cue starts (the last cue: until its own end). Speech is never slowed down:

- A cue that is shorter than its time is played at the base speed, and silence fills the rest
  until the next cue starts: `fits (padded 1.2 s)`.
- One that is a little long is sped up to fit, up to 1.35x: `sped 1.12x`.
- One that is far too long is spoken again more quickly (up to two more tries, same voice; a cue
  in saved voices only is not, since that would change nothing, and is just sped up), then
  sped up to fit, up to 2x: `redone 2, 1.6x`.
- One that still runs over pushes the next cues later, so cues never overlap: `pushed 0.8 s`.

The cue list marks how each cue was fitted, and a summary with the same name as the WAV
(`.fit.txt`) is saved next to it.

**Max length** on auto is only a guard against a take that never ends: it allows the text at a
slow pace, twice over, plus a few seconds. A subtitle take that still reaches it is made again
with twice the room instead of being kept cut, and the status line and the `.fit.txt` count how
often that happened. Typed text that is only saved is handled the same way; typed text that is
played as it is made gets more room, and if a piece still reaches the limit the status line says
so.

**Speed** is the base pace: each cue is first played at that speed, and any speeding up above works
on top of it (the total stays between 0.5x and 2x of the natural speech). A cue without a readable
timecode (missing, malformed, or ending before it starts) is spoken right after the cue before it,
after a 0.3 s pause; a file with no timecodes at all is read line by line, in order.

Subtitles with timecodes are rendered whole, so with **Play** or **Both** the file plays from the
start once it is completely written; **Save** or **Both** keeps it in the save folder. A plain text
file plays while it is made, as typed text does.

## Transcribing speech

The **Transcribe** tab writes speech down, with our own speech-to-text engines. Pick the model in
**Speech model** (Use File); **Default** is Cohere 2B (Best English). Record has its own **Speech model** menu,
which lists the models downloaded on this computer.

| Model | Download | Good for |
| --- | --- | --- |
| Cohere 2B (Best English) | 4.3 GB | The default: the most accurate, and fast on a GPU |
| Cohere Nano (Fast English) | 915 MB | Quick, and it writes nothing when no one speaks (good for subtitles) |
| Parakeet 0.6B v3 (Fast Non-English) | 2.5 GB | The fastest; writes 25 European languages, 16 of them ones Cohere does not (such as Swedish, Russian and Czech); a little less accurate than Cohere in English |
| Whisper Large v3 (Translate to English) | 3.1 GB | Translates into English, and writes the languages Cohere and Parakeet do not; the slowest |

Both Cohere models download by themselves after install (Nano first, one at a time; a model
already on the computer is never fetched again; a download that is cancelled or fails tries again
at the next launch). Until Cohere 2B is downloaded, Cohere Nano stands in for the default, and the
**Speech model** row says so. Parakeet and Whisper Large v3 (Translate to English) download from their **Download** button. Call
subtitles, Audiobook **Verify audio** and API requests that name no model use the Transcribe tab's
**Speech model**.

Large v3 Turbo is no longer offered: Cohere 2B was faster and more accurate on long
calls. A saved choice of it uses the default instead; its download stays in the models folder
until you delete it.

Cohere writes 14 languages (Arabic, German, Greek, English, Spanish, French, Italian, Japanese,
Korean, Dutch, Polish, Portuguese, Vietnamese and Chinese) and does not translate. With a Cohere model chosen, a transcript in one of the 16 European
languages Parakeet writes and Cohere does not (Bulgarian, Czech, Danish, Estonian, Finnish,
Croatian, Hungarian, Lithuanian, Latvian, Maltese, Romanian, Russian, Slovak, Slovenian, Swedish
and Ukrainian) is made by Parakeet 0.6B v3 (Fast Non-English) when it is downloaded. Any other
language, or Translate to English, is made by Whisper Large v3 (Translate to English); see
[Cohere Transcribe 2 models](#cohere-transcribe-2-models). This holds for Transcribe, Record,
call subtitles and the API. Parakeet writes 25 European languages (see
[Parakeet model](#parakeet-model)) and hands other languages and translations to Whisper the
same way.

**Languages by model.** Every language Cohere or Parakeet writes; Whisper Large v3 writes all of
these, and the 70 more listed under the table (100 in all).

| Language | Cohere 2B (Best English) and Cohere Nano (Fast English) | Parakeet 0.6B v3 (Fast Non-English) | Whisper Large v3 (Translate to English) |
| --- | :---: | :---: | :---: |
| Arabic | Yes |  | Yes |
| Bulgarian |  | Yes | Yes |
| Chinese | Yes |  | Yes |
| Croatian |  | Yes | Yes |
| Czech |  | Yes | Yes |
| Danish |  | Yes | Yes |
| Dutch | Yes | Yes | Yes |
| English | Yes | Yes | Yes |
| Estonian |  | Yes | Yes |
| Finnish |  | Yes | Yes |
| French | Yes | Yes | Yes |
| German | Yes | Yes | Yes |
| Greek | Yes | Yes | Yes |
| Hungarian |  | Yes | Yes |
| Italian | Yes | Yes | Yes |
| Japanese | Yes |  | Yes |
| Korean | Yes |  | Yes |
| Latvian |  | Yes | Yes |
| Lithuanian |  | Yes | Yes |
| Maltese |  | Yes | Yes |
| Polish | Yes | Yes | Yes |
| Portuguese | Yes | Yes | Yes |
| Romanian |  | Yes | Yes |
| Russian |  | Yes | Yes |
| Slovak |  | Yes | Yes |
| Slovenian |  | Yes | Yes |
| Spanish | Yes | Yes | Yes |
| Swedish |  | Yes | Yes |
| Ukrainian |  | Yes | Yes |
| Vietnamese | Yes |  | Yes |

Whisper Large v3 (Translate to English) only, 70 more: Afrikaans, Albanian, Amharic, Armenian, Assamese, Azerbaijani, Bashkir, Basque, Belarusian, Bengali, Bosnian, Breton, Burmese, Cantonese, Catalan, Faroese, Galician, Georgian, Gujarati, Haitian Creole, Hausa, Hawaiian, Hebrew, Hindi, Icelandic, Indonesian, Javanese, Kannada, Kazakh, Khmer, Lao, Latin, Lingala, Luxembourgish, Macedonian, Malagasy, Malay, Malayalam, Maori, Marathi, Mongolian, Nepali, Norwegian, Norwegian Nynorsk, Occitan, Pashto, Persian, Punjabi, Sanskrit, Serbian, Shona, Sindhi, Sinhala, Somali, Sundanese, Swahili, Tagalog, Tajik, Tamil, Tatar, Telugu, Thai, Tibetan, Turkish, Turkmen, Urdu, Uzbek, Welsh, Yiddish, Yoruba.

Whisper Large v3 (Translate to English) is OpenAI's Whisper large-v3 model: the app downloads OpenAI's own published
weights from Hugging Face (`openai/whisper-large-v3`: its `model.safetensors`, `config.json`,
`generation_config.json` and `tokenizer.json`), not a copy converted by someone else, and reads
them with our own engine.

**How fast.** One 73-minute recording of a two-person call:

| Model | Time | Accuracy |
| --- | --- | --- |
| Cohere 2B (Best English) | 2 min 58 s (about 25x real time) | 11 of 14 spot checks right |
| Whisper Large v3 Turbo | 4 min 59 s (about 15x real time) | Left out a whole 28-second passage |

Cohere 2B took about 40% less time, and was the more accurate. A long recording makes a fairer
speed test than a short clip: each run takes several minutes, so loading the model and starting
the GPU are a small part of the time.

Built-in GPUs other than Ryzen AI Max (Radeon 8040S, 8050S, 8060S) and NVIDIA GB10 are skipped by Auto, so the CPU is used.

![The Transcribe tab, Use File](docs/screenshots/transcribe-file.png)

A switch at the top of the tab picks **Record** (listen to an input, live; see below) or
**Use File**. The **Speech model** row, with its Download button, is in the first card of
either.

In **Use File**, open an audio file (WAV, MP3, FLAC or Ogg Vorbis, up to three hours) in the
**Audio file** card, choose the language or leave it on **Detect**, and click the red
**Transcribe** button in the bottom bar (it takes the place of Record); **Stop** ends it. The model loads the first time (a few
seconds) and stays loaded; it runs on the device Settings chooses for speech, next to the voice
model, which stays loaded too. When the GPU has no room left for it, it runs on the CPU. While speech to
text writes words down (here, a clip's words on the Voices tab, the web page or the API), the
GPU light on the bottom bar is green and says **GPU in use** (or **CPU in use** when it runs on
the CPU).

- **Translate to English** writes the speech in English, whatever language it is in. Only Whisper
  Large v3 (Translate to English) translates: with a Cohere or Parakeet model chosen, it makes the
  translation when it is downloaded. With the switch off, no model translates; each writes the
  language it hears.
- **Clean voice** cleans the file's audio before it is transcribed: the Voice Isolator model keeps
  the voices and removes background noise, music and echo. The model (256 MB) downloads into the
  models folder the first time. It is quick on a GPU; on the CPU it takes several times as long
  as the audio.
- **Word timings** find when each word is said, so subtitles follow the speech closely; off, each
  subtitle shares out its segment's time by length.
- **Separate Speakers** tells voices apart by how they sound (no extra model) and tags each subtitle with
  its voice: `[voice1]` in .srt and .txt, `<v voice1>` in .vtt, and in the transcript shown. **Auto**
  finds how many voices there are (up to 8) from where joining voices costs the most; when you
  know, choose the count (2 to 8), which is more reliable, above all for similar voices or a
  voice that says little in a long recording. It needs each
  word's time, so it turns on Word timings for that transcript. A new voice starts a new subtitle;
  in .txt, a line is tagged with the voice that says most of it. When only one voice is found,
  nothing is tagged. Off by default.

Save the transcript as **.srt** or **.vtt** subtitles (lines of up to 42 characters, two lines and
seven seconds at most per subtitle, breaking at sentence ends and pauses), **.txt** (one segment
per line) or **.json** (segments and words with their times, and the text as shown). **Speak as subtitles** opens it on
the Speak tab as subtitles, to speak it again in another voice. The web page has the same tab.

### Record: the microphone, live

The red **● Record** button at the bottom of the Transcribe tab (beside Help; it reads **■ Stop**
while recording; a timer at the right of its row shows how long it has run) listens to a
microphone and writes down what it hears, one phrase at a time, so another program on this computer (for example a chat bot) can
hold a spoken conversation with you. The button shows while the switch at the top of the tab is
on **Record**.

While recording, **‖ Pause** beside Stop pauses it: what is heard while paused is not written
down and is left out of the saved text, subtitles and audio, with no gap in them (the subtitles'
times still match the audio). The timer holds still and the button reads **● Resume**; click it to
go on in the same files. Each phrase's time of day in the saved text still counts the paused time.

![The Transcribe tab, Record](docs/screenshots/transcribe-record.png)

Its options are in four cards: **Input**, **Phrases**, **Save** and **Speak back**. Choose what
it listens to in **Input**:
any microphone, a virtual device that carries another app's sound, or **System sound: ...**, the
sound this computer plays (for example a call or a video in another app; on a Mac this needs
macOS 14.6 or later and access under System Settings, Privacy & Security, Screen & System Audio
Recording). **System default** follows the system's choice of microphone; the list is read again
each time it opens, so a microphone plugged in since shows up. An audio interface with more than
two inputs shows a channel list right of it: only that channel is heard (channel 1 to start), the
same choice the Call tab keeps for that device. The bar beside it shows how loud
the input is, after the rows below it. **Volume** (-24 to +12 dB, 0 to start), **Noise Gate**
(-50 to -30 dBFS: quieter sound fades out, gone 6 dB under the level; -40 to start) and **Compression** (2:1,
ceiling -3 dB, off to start) shape the input before it is written down and saved, the same row a
call's microphone has; they can be changed while recording and are heard at once. The
High-pass filter in Settings, Sound comes first for a microphone (not for System sound). A
phrase ends
when you pause: **Pause** on the same row is how long a quiet stretch ends it (0.65 seconds by
default, 0.5 to 3), so a breath mid-sentence does not. With **Smart ends** on (beside Pause, on
by default), the SAVA speech detection model listens too: a phrase ends as soon as your sentence
sounds finished, a pause mid-sentence does not end it, and coughs, knocks and music do not start
one. Then a quiet of the Pause, or 1.6 seconds if that is longer, ends a phrase the model is
unsure about. The model (51 MB) downloads into the models folder the first time Record starts
with Smart ends on; until it is ready, the Pause alone ends phrases. It runs on the CPU and uses
a few milliseconds per 40 ms of sound. With **Clean voice** on (beside Smart ends), the
microphone is cleaned before it is transcribed: the Voice Isolator realtime model keeps the
voice in front of the microphone and removes background noise and other voices. It runs on the
GPU, so the switch shows only on computers fast enough to run it live (at least 1.5 times faster
than real time); the app measures that once per version and GPU, in the background, the first
time the Transcribe tab opens, without downloading anything. The model (233 MB) downloads into
the models folder the first time Record starts with Clean voice on; until it is ready the
microphone is transcribed as heard. It adds about 0.15 seconds of delay. A phrase that goes on without a pause is
cut at its quietest moment once it reaches 25 seconds. While the Transcribe tab is open, the
phrase being said shows as it grows (about once a second), and each finished phrase stays in the
box.

While the app is speaking (from the window, the web page or the API), Record keeps listening
when **Listen while speaking** is on (for headphones; see below). With it off, Record does not
listen then, and for half a second after, so a program talking to you through speakers does not
hear itself.

Record uses the tab's language, and the default (Cohere 2B; Cohere Nano until 2B is downloaded)
unless **Speech model** in its Input card names another (it does not follow the model for files).
Cohere Nano writes each phrase down sooner, with a few more mistakes. While Record is on, the
speech-to-text model stays loaded on every tab. Record is off whenever the app starts, so the
microphone is used only after you turn it on.

Other programs on this computer listen to Record through the local API (see
[Local API for other apps](#local-api-for-other-apps)), one at a time: the program that asks
first is on the call, and the row says which; others are told the line is busy until it hangs
up, stops asking for 30 seconds, or you click **End call**. During a call, only that program may
play speech out loud through the API. Its replies start playing as soon as the first sound is
made, and a reply sent one sentence at a time plays as one, each sentence right after the last.

The first time, the system asks whether aiVoiceTools may use the microphone. On a Mac, if you
said no, turn it back on in System Settings, Privacy & Security, Microphone; a new build of the
app may ask again. On Windows, desktop apps need Settings, Privacy & security, Microphone, "Let
desktop apps access your microphone".

While Record is on, the start of the status line at the bottom (on every tab) shows a green **Mic is on**, so you can see at a glance
that the microphone is being heard (and that any app listening through the local API hears it
too). With Record off it reads **Mic is off**.

### Record: saving and speaking

The rows under **Record** has three switches for what happens to each phrase besides showing in
the box. Change them while Record is off; they apply the next time it is turned on. The line under them
shows the folder the files go to (the save folder, see [Settings](#settings)), with an **Open
folder** button. When the web page turns Record on, it uses the same choices:
input, output, voice and switches. Other apps cannot turn Record on; only the window and its web page can.

- **Save text** also writes each phrase to a text file, one line per phrase with the time it was
  said: `livechat-2026-11-23-182400.txt`.
- **Save audio** records everything the input hears to a WAV file, with subtitles for that
  recording in an `.srt` file of the same name, written as each phrase is heard. The subtitles'
  times match the recording, so the pair opens together in a video editor or a player. While the
  app is speaking (and Record is not listening), the recording holds silence, so the times stay
  right. **Format** under it picks **WAV**, **MP3** or **Both** (WAV to start): the recording is
  written as a WAV while Record is on, and with MP3 or Both an MP3 of the same name (mono,
  128 kbit/s) is made when Record is turned off; with MP3 the WAV is then removed.
- **Speak** says each phrase aloud as soon as it is written down, in the saved voice chosen
  beside it (voices you saved on the Voices tab). A whole phrase at a time sounds natural;
  phrases are spoken one after another, in order, and the next one is made while one plays.
- **Output** chooses where Speak plays: speakers, a particular pair of headphones, or a virtual
  device that carries the sound into another app. **System default** follows the system's
  choice. The list is read again each time it opens.
- **Listen while speaking** (on by default) keeps Record listening while the app speaks, so
  nothing you say is lost. Use headphones with it: with speakers, the microphone would write
  down the app's own voice. Turned off, Record stops listening while the app speaks (and for
  half a second after).
- **Translate to English** (in Phrases, off by default) writes each phrase in English, whatever
  language is spoken, in the transcript, the text file, the subtitles, the API stream and what
  Speak says. As on Use File, Whisper Large v3 (translations) does the translating, so it must be
  downloaded (Use File's Speech model menu); if it is not, Record says so when it is turned on.
  Whisper is slower than Cohere, so phrases show a little later.
- **Separate Speakers** tells voices apart. Each time the speaker changes, the time and the speaker's
  name (**Speaker 1**, **Speaker 2**, ...) are written before what they say: in the transcript,
  the text file, the subtitles (as `[Speaker 2]` at the start of the line) and the API stream.
  Voices are told apart by their sound alone, one phrase at a time, so a label never changes
  once written; short phrases (under about half a second) keep the last speaker. It is the same
  setting as **Separate Speakers** for audio files.

With both **Save text** and **Save audio** on, the three files share one name. A new set is
started each time Record is turned on; an existing file is never replaced.

## Calls

![The Call tab](docs/screenshots/call.png)

The **Call** tab carries live voice between copies of aiVoiceTools on
different computers, over the Internet or a local network. Everyone in a call hears everyone else
and never themselves. **Headphones are required**: there is no echo removal, so speakers would
send the others their own voices back.

While Host is on or you are in a call, the GPU is left to the call: the voice model and
speech to text are unloaded (speech to text loads again only to make a recording's subtitles,
and goes once they are done; with LiveChat on it stays, as LiveChat needs it). The other tabs
are dimmed, apart from Settings, until you hang up or turn Host off, and the local API refuses
speech and transcripts meanwhile. The voice model loads again when you next open Speak or
Voices.

Calls are started, hosted and recorded only from the window or its web page; other apps on this
computer cannot press the Call tab's buttons through the local API (see
[Keys for the local API](#keys-for-the-local-api)).

**Hosting a call**

1. Turn on **Host**. The app uses port 7171 (UDP), or a new random port (10,000 to 65,535) when
   7171 is in use on this computer, asks the router to open it (UPnP, then PCP, then NAT-PMP) and finds this computer's Internet address. The port stays
   open while Host is on and closes when Host turns off or the app quits.
2. Send the address shown (like `203.0.113.5:47100/k7m2q9ab`) to the others yourself, by text
   message for example. **Copy** puts it on the clipboard. The part after the slash is a one-time
   code: a caller without it is turned away, and a new one is made each time Host turns on.
3. Turning Host on also joins you to your own call. While **Your name** is still empty, you join
   as "Host"; a name you typed is kept. To end the call, turn Host off (guests turn **Join**
   off).

Once the call is going, the arrow at the right end of the **Host a call** heading folds the card
to its Host row, as turning Host off would, but the call keeps going: the addresses, Call a
guest, App Input, Browser Input, Local guest and the recording rows hide until you press the
arrow again. Pressing **Record** folds it too, and Stop opens it again. While a take records, a
timer (H:MM:SS) at the right of the Record row shows how long it has run (paused time left out);
after Stop it shows the take's length. A guest's **Join a call** card has the same
arrow while in a call. Each card opens again when its call ends.

Behind a router the address shown is the outside (Internet) address. On the same local network,
most routers can't reach their own outside address from inside, so send the local address shown
under it instead (it has its own **Copy**).

If the router's own Internet address is in the range providers share among customers
(carrier-grade NAT, 100.64.0.0/10), no port can be opened and the tab says this computer can't
host; you can still join other people's calls, or call guests who wait for you (see
**When the host can't be reached** below). If the router reports a private address, or one
that differs from what the Internet sees, another router (often the provider's modem) may sit
in front of it: the tab notes this, and if callers from outside get no answer, forward the UDP
port on that one too, or turn on its bridge or passthrough mode. If the router has UPnP, PCP and
NAT-PMP turned off, forward a port on the router yourself and turn on **Use my own port** in
Settings with that port.

On Windows, the setup program adds a Windows Firewall rule ("aiVoiceTools calls") that lets
aiVoiceTools receive calls on any port. If the rule is missing, the Host a call card
says so, and calls need aivoicetools.exe allowed in Windows Security under "Allow an app through
firewall".

**A local guest on their own headset**

A second person at the host's computer can join the call on a USB headset of their own. In the
**Host a call** card, with Host on, turn on **Local guest**, type the **Guest name** and pick the **Guest
microphone** and **Guest headphones**: the headset's own, not yours. The guest joins once Host is
on and both are chosen, and is in the sessions list like anyone calling in: their own track,
recording and level meter, and their headphones play everyone but themselves. The headset is
remembered for next time. On an audio interface the guest can share yours on other channels:
pick the guest's own mic channel and headphones pair in the lists right of **Guest microphone**
and **Guest headphones** (for example you on input 1 and outputs 3-4, the guest on input 5 and
outputs 7-8); each of you keeps your own choice. The guest's microphone and headphones can be changed during the call
and during a recording, the same way as yours; the guest's name is fixed while they are in the
call. A Bluetooth
headset drops to a lower-quality mode while its microphone is open, so a USB or wired headset
sounds better.

**Other apps in the call: App Input and Browser Input**

Two other apps on the host's computer can join the call, each with its own track and recording:
**App Input** (a jingle player, a music player, an AI voice app) and **Browser Input** (a web
browser, for example someone on a web call or a page that plays sound). The two work the same way,
each with its own pair of audio devices. aiVoiceTools carries these devices (**aiVoiceTools
Devices**). It installs them the first time it starts, and on every start it checks their version
and updates them when a newer copy came with the app. The Mac asks for your password and Windows
asks for administrator approval, and the sound stops for a moment while they install. On Linux
nothing is installed and nothing asks for approval: while an input is on, the app makes its devices
itself in PipeWire (the sound system of current Linux desktops), and they go away when it turns off
or the app quits.

In the **Host a call** card, with Host on, the **App Input** and **Browser Input** rows come first.
Turn one on and its name row appears under it (**App Input name**, **Browser Input name**): type
what everyone sees for that sound. The level meter on the row shows what the app plays, before Mute, so it moves while the input is muted too. These
devices appear in other apps (on a Mac and on Linux each pair while its switch is on, and Full Mix
while either is on; on Windows whenever the driver is installed):

- **aiVT App Feed** and **aiVT Browser Feed**: audio coming into aiVoiceTools. Choose one as the
  other app's speaker or output; what the app plays joins the call.
- **aiVT App Mix** and **aiVT Browser Mix**: audio going out of aiVoiceTools. Choose the matching
  one as that app's microphone or input. It carries everyone in the call except that app's own
  sound, so the app and the browser hear each other.
- **aiVT Full Mix**: audio going out of aiVoiceTools, for a recorder. It carries the whole call,
  both inputs included.

Three examples:

- **An AI voice app as a guest.** In the AI app, set the speaker to **aiVT App Feed** and the
  microphone to **aiVT App Mix**. It hears everyone in the call and answers into the call, and
  never hears its own voice back.
- **Someone on a web call.** In the browser's call page, set the speaker to **aiVT Browser Feed**
  and the microphone to **aiVT Browser Mix**. The person on the web call hears everyone else and
  joins the call as one more guest.
- **An external recorder for a backup recording.** In the recorder, set the input to **aiVT Full
  Mix**. It records the whole call, every guest and both inputs included.

Each input joins once Host is on. An app with no device setting of its own uses the computer's
default output: choose its Feed in the sound settings while it plays. The devices are mono, 48 kHz.
They never become your default speakers or microphone.

To remove aiVoiceTools Devices, press **Remove app audio driver** in Settings, Call (turn App
Input and Browser Input off first). aiVoiceTools then leaves them off until you press **Install app audio driver**
there. On a Mac you can also run this in Terminal:

```
sudo rm -rf /Library/Audio/Plug-Ins/HAL/aiVoiceToolsDevices.driver; sudo pkgutil --forget com.taketwopartners.aivoicetools.devices; sudo killall coreaudiod
```

On Windows the devices are a small audio driver. Until it has a Microsoft signature (pre-releases),
Windows loads it only on a computer in test mode, which Secure Boot does not allow; aiVoiceTools
then says **Unavailable: Secure Boot is on** (or that test signing is off) on the Call tab and in
Settings instead of installing it. See
[Pre-release limitation: Windows with Secure Boot on](#pre-release-limitation-windows-with-secure-boot-on).
To install or remove it by hand, open a command prompt as administrator in the **devices** folder
next to aiVoiceTools.exe and run:

```
aivoicetools-devices-setup.exe install aivoicetools_devices.inf
aivoicetools-devices-setup.exe remove aivoicetools_devices.inf
```

**Joining a call**

Type **Your name**, turn on **Join** in **Join a call**, paste the address the host sent into
**Host address** and press **Call Remote**. If nothing answers within 15 seconds, the status line
says so, with what to check. Turning **Join** off leaves the call. Host is off while you are in someone else's call.

**When the host can't be reached**

Only one of the two computers needs a port that can be reached from the Internet. If the host
can't be reached (a phone on cellular, or a provider that shares one address among customers),
the guest can wait for the host to call instead:

1. The guest turns on **Join**, then **Wait for host**. Like Host, this picks a port (or the one
   from **Use my own port** in Settings), asks the router to open it, and shows an address with a
   one-time code (like `203.0.113.7:51200/p3q4r5s6`) with **Copy**, plus a local address for the
   same network. The guest sends it to the host.
2. The host, with **Host** on, pastes it into **Call a guest** and presses **Call**. The line
   under it says when the guest answered, or why not.

From then on the call is the same as one the guest dialed: the guest is in the sessions list,
starts muted, records and uploads its track, chats, and can be kicked. Both computers still
prove they hold the code, so a computer that finds the guest's open port can't pose as the host.
The guest's port takes no one else once the host is in, and closes when the call ends; turning
**Wait for host** (or **Join**) off stops waiting. A host can call several waiting guests one after
another from the same row: the box clears once a call is on its way, so paste the next address
and press **Call** again; each guest keeps its own line under the row, and those already in stay
in. Others can still dial in as usual. If neither computer can be reached, no call can be made:
aiVoiceTools uses no server in the middle.

**Sessions**

The sessions list shows who is in the call (grayed out when not connected). The host's computer
sees everyone and can rename and mute anyone; a remote sees only its own session and can rename
and mute only itself. The names show in full, up to 40 characters. A muted session is heard by no one. Each session has
one **Mute**, linked between the host and that session: either side can turn it on or off, the
last change wins, and both see the same. Everyone who joins the host's call (remote callers, App
Input, Browser Input and the Local guest) starts muted: the host, or the guest itself, turns
**Mute** off once they are ready. The host's own row starts open. During a call the **spacebar** turns your own **Mute** on and off, on any tab, except while you are typing in a text box. The **Status** light beside each name shows
the share of its sound packets lost in the last minute: green under 4%, yellow from 4% to 15%, red
over 15%, and red at once after a second with no sound at all. Hovering over it shows
the numbers: packets lost, the round trip to the host, jitter (how unevenly packets arrive)
and how long this computer holds that voice before playing it, and the Volume, Noise Gate and
Compression that person's own computer says it applies to its microphone (it is applied there,
before sending). That hold grows by itself when packets start arriving unevenly and shrinks
again after calm stretches, so after a bad stretch (red, then yellow) the sound clears on its own
once the link is good again. Beside each **Mute** switch a meter shows that
session's live level: your own microphone on your row, each voice as heard here on the others.

On the host's computer each guest's row has a **Kick** button just right of their name. Press
it, then press **Kick now?** within a few seconds to confirm. The guest is disconnected and sees "The host
removed you from the call." Their row goes away, and the call goes on for everyone else. A
removed guest cannot join again from the same Internet address, even with the token, until you
turn Host off (turning Host on again makes a new address and token anyway). Anyone else who
joins from that same address, such as a second guest on the same home network, is refused too.
Kicking the **Local guest**, **App Input** or **Browser Input** turns its switch in the Host a
call card off; turn it on again to bring it back (seats on the host's own computer are never
refused).
If you kick a guest while recording, their voice up to that moment stays in the take: it is
taken from the call copy the host's computer keeps of each guest, so it has call quality rather
than the guest's own microphone recording. If you kick a guest after Stop while the host still
waits for their recording, the take uses their call copy instead, and the take's note says so.

Each session also has a **Volume** slider (-24 to +12 dB, 0 dB to start) to turn that person up
or down so everyone is about as loud, a **Noise Gate** slider (-50 to -30 dB, -40 dB to start),
which fades out sound quieter than its level (3 dB under keeps half, 6 dB under is fully
closed). The light right of each Noise Gate is red while the gate fades that person's sound out
and gray while the sound passes (and while muted). It opens exactly at the level chosen: with the gate at -30 dB and no one speaking,
nothing goes out and the seat's meter stays empty. For a quiet microphone (such as a low line
input), move the slider down under the voice. Only the host's computer sets them, for every session including its
own; a remote sees its own. Compression is one switch for everyone: **Compression** in
Settings, Sound (2:1, never over -3 dB), the same switch as for speech made in the app. It
is still applied to each person's own track, and the host's setting is used for every guest.
The host's computer remembers Volume and Noise Gate by name: when a
name it has set them for is in the call again (App Input and Browser Input included), it gets the same
settings back, even after the app restarts; a new name starts at the defaults. They apply to the live sound everyone hears, and to
each voice in the multitrack WAV (below); the single recordings keep the microphone as it was.

**Chat**

Under the sessions list, while you are in a call, a **Chat** box lets everyone in the call (the
host and every guest) send short text messages that everyone sees. Type in the box at the bottom
and press **Send** or Enter. Each line shows when it arrived, who wrote it and the text; long
lines wrap to the window, and the list scrolls up and down, keeping the newest line in view.
The chat grows to fill the room left in the window, so folding the cards above gives it more.
Web links (starting with `http://` or `https://`) are underlined: click one to open it in your
browser. A message can be up to 1,000 characters, on one line (line breaks become spaces, and
hidden characters that change how text shows are dropped). The window keeps the last 500 lines.
A guest can't take the name `Host` or the host's own name. The chat starts empty when you join and is
gone from the window when the call ends. A guest whose host runs an older version without chat sees a note instead of the
box; a guest on an older version stays in the call without the chat.

**Recording a call**

Host and Call Remote start a call that is not recorded, so everyone can talk first. When
everyone is ready, the host presses **Record** at the bottom of the Call tab; it turns into
**Stop**, and the others see "Recording". The **Call Record** light in the bottom row blinks green on
every computer in the call while it records. Each computer records its own microphone as it comes
in (48 kHz, 24-bit mono WAV), silent while muted, straight to `<time>-<name>-backup.wav`, which
is never changed afterwards for any reason; someone who joins during
the recording is recorded from then on. The host's computer also keeps a copy of each guest as
heard in the call ("call copy"), in case a guest's own recording never arrives; it stays after
the guest's own recording is in, to compare or delete by hand. Each guest's computer keeps both
sides of the call too: its own `<time>-<name>-backup.wav`, which stays after it is sent to the
host, and `<time>-<name>-incoming.wav`, the call as that guest heard it (the host, App Input,
Browser Input, local guests and the other guests, mixed as they played there; 48 kHz 24-bit
mono). The incoming copy is the ordinary call sound the guest already gets, not a better copy
sent for it, so it sounds like the call did; it is a backup only and is not sent anywhere. App
Input, Browser Input and a guest seat on the host's own computer make no incoming copy, since the
host's folder already has everything. Each recording's files go in a
folder of their own inside the save folder, named after when the recording started
(`2026-11-25 06-10-00`); on the Call tab, **Open folder** opens the last recording's folder.

**Stop** ends the recording; the call stays connected. Each guest's computer then sends its
recording to the host on its own, in 1 MB parts, each checked on arrival; a broken-off sending
picks up where it stopped, and the whole file is checked before it is kept. The **Recording**
column shows Waiting, then Saved. If a guest's recording makes no progress for 60 seconds (or the
guest leaves or gives up), the host stops waiting and uses that guest's call copy, so the take
still finishes; the take's note says so. A guest the host heard nothing of is left out, with a
note.

**‖ Pause** beside Stop (host only) pauses the take without ending it: the call goes on as
before, the timer holds still and the button reads **● Resume**, and the others see "Recording
paused". Nothing said while paused is kept in any file on any computer: every recording,
`<time>-<name>-backup.wav` included, along with the call copies and the incoming copies, gets
silence for the paused time, so they keep their length and line up (the copies of the call as
heard stay silent for half a second after Resume too, for sound still on its way). The finished
files (each `<time>-<name>.wav`, the multitrack, mono and MP3 files, and the subtitles) leave
the paused time out altogether, cut from each voice at the same moment. A guest on an app
version from before Pause still records itself while paused; its finished files are cut as
usual, but its own backup keeps that time, and the take's note names it. Stop while paused ends the take as usual.

Hanging up (turning **Join** off) is grayed out while recording, and after Stop until the recordings are safe: for a
guest until the host has its recording, and for the host (with Host off) until every guest's
recording is saved. A guest whose recording could not be sent after five tries may hang up; its
own copy stays in its recording folder (for App Input, Browser Input and a guest seat on the host's
own computer, in the temporary staging folder the message names).

On the host, a **Finishing** row under the Host switch shows what happens after Stop: whose
recording it is waiting for, then each step on the recordings (Clean Audio, Noise Gate and
Compression, Normalize Loudness, the multitrack and mono files, the MP3, and the subtitles), with a
bar and about how long is left: for the step running now, and, when more steps follow, for all of
them ("about 30 s left (about 6 min for all steps)"). The status bar shows the same. The time left
is learned from each recording this computer finishes.

Once every recording is in, the recording's folder on the host has (`<time>` is when the
recording started):

- `<time>-<name>-backup.wav` for each session (the host, every guest, App Input and Browser
  Input): its microphone as recorded, with no Volume, Noise Gate or Compression (only the
  High-pass filter, when it is on in Settings). It is written once and never changed: every
  other file below is made from it. A guest whose name has letters outside plain ASCII
  (accents, Korean and so on) also has its session number in its file names, such as
  `<time>-<name> 3-backup.wav`, since macOS treats differently written forms of a letter as
  one file name;
- `<time>-<name>.wav` for each session: the finished voice. It starts as a copy of its backup (a
  file of its own, never read-only even when the backup is) with the paused parts left out, then
  Clean Audio (when on), that
  session's Noise Gate and Compression as they were during the recording, and Normalize Loudness
  (when on) are applied to it, in that order;
- `<time>-multi.wav`: every voice in one file, one mono channel each (the host first, then the
  guests in the order they joined, then App Input and Browser Input), lined up in time, 48 kHz 24-bit, each channel named after
  its session (in an iXML chunk, which most audio editors read). Each channel is that
  session's `<time>-<name>.wav` (already gated and compressed) with its Volume as it was during
  the recording, following each change the host made; the Noise Gate never takes out speech (see
  below);
- `<time>-chat.txt`: the call's chat, when anyone wrote in it, saved at Stop. It holds the lines
  since the call began (or since the last recording stopped; at most the last 500 before Record,
  and every line during the recording), one per message: the clock time,
  the place in the recording (`00:01:23`, or `before` for a line sent before Record), the name
  and the text.
- `<time>-<name>.srt` for each session: what that person said, from speech to text (the model
  chosen on the Transcribe tab), timed to their own recording; a line with no speech under it
  (something the model made up out of silence, such as "Thank you.") is left out;
- `<time>-multi.srt`, or `<time>-mono.srt` with **Merged Mono** on (to match the mono WAV and
  MP3): everyone's subtitles together in time order, each line starting with the person's name
  in brackets, timed to the multitrack WAV (and the mono mix, which shares its clock);
- `<time>-mono.wav`, with **Merged Mono** on: the multitrack WAV mixed down to one mono WAV,
  turned down as a whole if needed so it never clips; with Normalize Loudness on, the mix is
  then brought to -16 LUFS too;
- `<time>-mono.mp3`, with **Merged Mono** on: made every time beside the mono WAV, the same mix
  as an MP3 (mono, 128 kbit/s, the app's own encoder). With Merged Mono off there is no mono mix,
  so no MP3 either.

The switches in the **Host a call** card on the Call tab, under the addresses (shown while Host is
on), choose what is made. **Multi Master** (on to start) makes the
multitrack WAV and the combined subtitles; with it off, only each person's own WAV and subtitles
are kept. **Merged Mono** makes the mono mix and shows only while Multi Master is on.
**File Cleanup** (Settings > Call, off to start) keeps only a take's main files once everything
after Stop is saved, subtitles included: with Merged Mono on, `<time>-mono.mp3` and
`<time>-mono.srt`; with Multi Master on and Merged Mono off, `<time>-multi.wav` and
`<time>-multi.srt`; every other file of the take is deleted. With Multi Master off, each
person's `<time>-<name>.wav` and `.srt` are kept and only the backups and call copies are
deleted. Nothing is deleted when a file to keep was not saved (for example, the subtitles
failed), and the Call tab says so. Off keeps every file, as before.
On a remote guest's computer, File Cleanup deletes the guest's two files of the take (its own
`<time>-<name>-backup.wav` and the call as it heard it, `<time>-<name>-incoming.wav`) only
after the host confirms the whole recording arrived and checks out, and then deletes the take's
folder (named for the recording's date and time) when nothing else is in it. If the upload
fails, both files stay.
**Clean Audio** (off to start) runs each person's recording, the host's own included, through
the Voice Isolator once every recording is in, before anything else is made from it: background
noise, music and echo are removed and the voice is kept. It works on each `<time>-<name>.wav`, never on the backup, so the multitrack WAV, the mono mix and the subtitles are all made from clean
voices. It uses the GPU (the CPU without one), and the model (256 MB) is downloaded into the
models folder the first time. A recording that cannot be cleaned is kept as recorded, and the
Call tab says why. Cleaning only ever takes out noise: a quiet recording (a low line input) is
brought up for the cleaner and back down after, and when the cleaned recording would have lost
more than a fifth of its speech (or the GPU gave back numbers that are not sound), it is cleaned
again on the CPU, and the rest of the take with it; only if the CPU cannot clean it either is it
kept as recorded. The recordings of App Input and Browser Input are never cleaned, since they are
often music or other sound the cleaner would remove.
**Normalize Loudness** (off to start, under Clean Audio) then brings each person's recording to
the same loudness: it is measured the EBU R128 way (ITU-R BS.1770) and its level changed so it
lands at -16 LUFS, with its true peak kept at or under -1 dBTP by a look-ahead limiter, so a
recording with sharp peaks still reaches the target. It runs after Clean Audio and
before the multitrack WAV, the mono mix and the subtitles are made, so they all use the evened
recordings, and each person's Noise Gate level moves with their recording, so it still sits as
far under the voice. A very quiet recording (someone who stayed muted) is turned up by at most
24 dB, so room noise does not become as loud as speech. Only each `<time>-<name>.wav` (and the mono mix) is changed, never a backup and never the live call. A recording with no sound in it is left as it is; one too short to measure (under 0.4 s) keeps its level but still has its peaks held at or under -1 dBTP.
The steps after the call (the copies, Clean Audio, the Noise Gate and Compression, Normalize
Loudness, the multitrack and the mono mix) write to `aivoicetools.log` in the app's data folder
(on Windows `%APPDATA%\aiVoiceTools\data\aivoicetools.log`), in lines starting with `call:`:
any step that fails always, and with Settings > **Debug log** on, each step's result, time and
levels too.

The subtitles are made after Hang up opens, so the call can end while they are being made; the
Call tab says when they are saved. Without a speech-to-text model downloaded, the WAVs are saved
and the tab says why there are no subtitles.

**LiveStream**

**LiveStream** (off to start, at the bottom of the **Host a call** card) sends the call live to
an Icecast server of your own while you host: your voice and everyone you hear, mixed to one
mono track, as MP3 (128 kbit/s, 48 kHz). Turn it on, then fill in the rows under it:

- **Server**: the server's address and port, for example `stream.example.com:8000` (8000 when
  no port is given). A whole address such as `http://stream.example.com:8000/live` also works.
- **Mount**: where listeners find the stream, for example `/live`.
- **Username**: the server's source login, `source` unless the server set another.
- **Password**: the server's source password.

The light beside the switch is green while the stream is going out, orange while it connects,
and red when it is not streaming, with the reason under the switch (a wrong password, a mount
point already in use, a server that cannot be reached). The stream starts once your call is
open and stops when Host is turned off or LiveStream is switched off. If the connection drops,
the app tries again by itself, waiting a little longer after each failed try (up to 30 s).
The call itself never waits on the stream: when the connection is too slow, sound is left out
of the stream, never out of the call. While you type in a box, the stream keeps its old
settings; it moves to the new ones when you click away. Listeners hear the call about as you
do, with each guest's Noise Gate, Volume and Compression; muted voices are silent there too.
See [LiveStream to an Icecast server](#livestream-to-an-icecast-server) for the details.

**Sound cards**

**Microphone** and **Headphones** pick the sound cards for calls (the system's default unless
chosen). They can be changed at any time, during a call and during a recording: the call
switches to the new card at once without dropping. Your recording keeps going through the
switch; the moment between the old card closing and the new one starting is recorded as
silence, so the recording keeps its length and stays lined up with everyone else's. Cards with
another sample rate are turned into 48 kHz mono. A stereo microphone is mixed into one channel;
an audio interface with more than two inputs shows a channel list right of **Microphone** (and of
**Guest microphone**), and only that channel is heard, channel 1 unless you pick another. On a
Mac the list shows the names the interface gives its channels (the names in Audio MIDI Setup).
All of an interface's inputs are never mixed together: its loopback channels carry what the
computer plays, so the others in the call would hear themselves. The channel is kept for each
device and can be changed during a call and a recording. **Headphones** on an interface with
more than two outputs show a pair list right of them (and of **Guest headphones**): the call
plays the same mono sound on that pair only, 1-2 unless you pick another pair or **All
channels**.

**Headphone volume**, under **Headphones**, is the computer's own volume for the Headphones
device: the same level the volume keys and the system's sound settings change, so it stays set
after the app closes. The app does not change its sound to do it. On a Mac it is the device's
volume, on Windows the output's volume, and on Linux the PipeWire output's volume (through
`wpctl`, which comes with PipeWire's WirePlumber). A device the computer cannot turn up or down,
such as many audio interfaces and HDMI outputs, shows the slider grayed out: use the device's
own knob.

**Mic in Headphones**, under **Headphone volume** (off to start), plays your own microphone
straight into your headphones, raw, while you host or are in a call, so you can hear how long the
trip takes: the row shows **Delay about N ms** while it plays. It is for your own seat only, never
the Local guest's, and has no echo handling, so use it with headphones.

If the microphone or headphones in use are unplugged during a call, the call goes on with the
system's default and the You card says so in orange; once the chosen card is plugged in again,
the call goes back to it. Calls send 48 kHz mono voice, encoded with Opus.

## Audiobooks

The **Audiobook** tab turns a book into an audiobook.

- **Book:** **Open book** takes an EPUB (`.epub`) or a plain-text file (`.txt`). The tab shows
  the title, author, number of chapters and about how long the book will take to hear.
  - **EPUB:** the chapters come from the book's table of contents. The title, author and cover
    are read from the book. A book with DRM copy protection (Adobe, Apple or Readium LCP, or
    encrypted text) is refused with "This book is copy-protected, so aiVoiceTools can't read it.
    Use a DRM-free copy." The protection is never removed. Scrambled fonts alone are not copy
    protection, so those books open.
  - **Text:** a line such as `Chapter 1`, `CHAPTER XIV. The End`, `Chapter twenty-one`,
    `Prologue` or `# Any title` starts a chapter. Hard-wrapped lines are joined into paragraphs,
    and UTF-8, UTF-16 and Windows-1252 files all read correctly. Voice tags such as
    `[voice1=Calm narrator]` work as they do in typed text.
  - Text before the first chapter becomes an **Intro** file. A contents list or a short part
    page is read with its neighbor instead of making a file of its own.
  - The Project Gutenberg header, license and `[Illustration]` marks are left out.
  - **Footnotes and endnotes are skipped**, along with the marks that point to them.
- **Voice:** pick the saved voice the book is read in from the list. It starts as the Speak
  tab's saved voice, and picking one here doesn't change the Speak tab (so a long book keeps its
  voice while you use Speak for other things). Audiobooks use saved voices only: a designed
  voice has to be saved on the Voices tab first. Speed and delivery come from the Speak tab,
  and the Settings sound chain (Noise Gate, Compression, Normalize speech) applies.
- **Output:**
  - **Format:** **MP3** or **M4B**.
    - **MP3:** made with the app's own encoder, mono, 64 kbit/s. Each file carries the chapter
      title, author, book title, track number and cover. Plays anywhere.
    - **M4B:** one audiobook file named after the book, with chapters that audiobook players
      show (both the Apple style and the style most other players read), the title, author and
      cover, and the "Audiobook" mark that tells players to keep your place. AAC-LC, mono,
      64 kbit/s (96 kbit/s on Windows, the lowest its encoder takes), so it is smaller than the
      MP3s at the same quality. Each chapter is first saved as an `.aac` file, so a stopped
      book goes on at its next chapter; when the last chapter is made they are put in the book
      and the `.aac` files are removed. macOS and Windows use their own AAC encoder. On Linux
      M4B needs ffmpeg: if it is missing, the tab shows the command that installs it, with
      **Copy** and **Check again** (see
      [M4B on Linux needs ffmpeg](#m4b-on-linux-needs-ffmpeg)).
    - A book started in one format is made in that format; switching format starts a new book
      in its own folder.
  - **Chapters** (MP3 only, on by default): one MP3 per chapter, named `01 Chapter 1.mp3` and so on.
    Off: once every chapter is made they are joined into one MP3 named after the book, with
    chapter marks that players show, and the chapter files are removed. A book whose name
    would be a chapter's file name too (a book called `01 Intro` with a first chapter `Intro`)
    gets ` (book)` added, so the book never replaces a chapter.
  - **Folder:** each book gets a folder named after it, in the save folder (Settings) at first.
    **Change…** picks another folder for audiobooks only; **Use save folder** goes back.
- **Checks:**
  - **Verify audio** (on by default): each piece (a sentence or a few) is written down with
    speech to text and compared with the book, word by word. Up to one word in ten may differ
    (at least one), and numbers written as digits may be heard as words. Speech to text's own
    spellings count as the same word: capitals, punctuation, hyphens and apostrophes
    ("e-book's" for "Ebooks"), one word heard as two or two as one ("e book", "everyone"), an
    `s` more or less, and one letter off in a longer word ("color" for "colour"). A piece that differs
    more is made again, up to 3 times. If it still differs, the book pauses with a **Check this
    piece** card that shows the text and what was heard:
    - **Edit and retry:** fix the text (for example spell out a name the way it sounds) and the
      piece is made again.
    - **Keep anyway:** keep the last take and go on.
    - **End here:** stop the book. Finished chapters are kept and this chapter is made again
      next time.
  - Verify audio makes a book slower (each piece is also transcribed) and needs a
    speech-to-text model, downloaded once on the Transcribe tab. The speech-to-text model stays
    loaded beside the voice model while the book is made. When the book ends, the message says
    how many pieces were checked and made again.
- **Make** (the green button in the bottom bar) starts. **Now reading** shows the chapter being
  spoken, its text, how many chapters are made, about how long is left, and the speed: how many seconds of
  audio are made per second (for example `Speed 1.9x`: a 1-hour book takes about 32 minutes).
  Time spent waiting on a Verify audio pause is not counted. While one chapter is
  spoken, the one before it is turned into MP3 and its WAV removed.
- **Stopping and going on:** **Stop**, closing the app or a crash keeps every finished chapter.
  The book stays open in the tab (also after a restart), and **Make** goes on at the next
  chapter; the chapter that was being spoken is made again from its start. Progress is kept in
  `audiobook-progress.json` in the book's folder. A book file that changed size starts over in
  a new folder; an edit that keeps the size makes again only the finished chapters whose text
  changed.
- **The local API waits for the book:** while a book is being made, from **Make** to its end or
  **Stop**, other programs' speech and transcript requests are answered busy at once (503 with
  `Retry-After`), so nothing slips in between chapters. See
  [Busy while a book is made](#busy-while-a-book-is-made).

## Settings

**Settings** opens from the sliders button at the top right, just right of the Donate heart
(it is lit while the settings show; press it again to go back to the tab you were on). It has one card per section, in this order: **General**,
**Sound**, **Engine**, **Call**, **Advanced (Danger)**, **License** and **About**; General and
Sound start open, and clicking a card's title opens or closes it. The Local API switch is on the
**API** tab, not here.

![Settings](docs/screenshots/settings.png)


- **General**: theme (Auto, Dark, Light; Auto follows the system), text size (Small, Default, Large, Larger: everything in the window grows or shrinks together, and a larger size makes the window bigger to fit) and the save folder.
  **Clean up transcripts** (on by default) tidies the final text of the Transcribe tab, call
  subtitles and the speech-to-text API: a phrase said three or more times in a row (a loop speech
  models sometimes fall into) is kept once, filler sounds such as "uh", "um" and "hmm" are taken
  out ("um" stays in Portuguese, German and Icelandic, and "er" is taken out of English only), a short word written
  twice ("the the") is kept once, and text written all in capitals is put in sentence case.
  Subtitle timings follow the words that are left. Live text while recording is never changed.
  Turn it off to get exactly what the speech model heard.
- **Normalize before transcribing** (the Transcribe tab's Options, off by default): after Clean
  voice, the audio is brought to -16 LUFS (EBU R128, true peak at or under -1 dBTP) before it is
  written down, which helps very quiet or very loud recordings. Your file is not changed. It is
  used for the Transcribe tab, call subtitles and the speech-to-text API (`normalize`), not for
  LiveChat.
  **Pronunciation dictionary** (off by default) says words your way before they are spoken:
  in Speak text, subtitles, text files, the web page and the local API. **Open File** opens
  `dictionary.txt` in your text editor; it lives beside `settings.toml` (on a Mac
  `~/Library/Application Support/aiVoiceTools/dictionary.txt`). Put one entry per line as
  `word = how to say it`, for example `GIF = ghif` or `SQL = sequel`; the left side may be a
  short phrase. Lines starting with `#` are notes. Matching ignores capital letters and only
  replaces whole words (`cat` never changes `category`); when entries overlap the longest wins,
  and bracket tags such as `[voice1]` or `[pause 1s]` are never changed. The file is read at
  launch and each time the switch is turned on, so after editing it turn the switch off and on.
  The row says how many entries were loaded and which lines could not be read. While the
  dictionary is in use (switch on, at least one entry), a green **Dictionary** light shows at
  the bottom of the window and the web page; hover it for the entry count and the file.
- **Debug log** (off by default, under the Pronunciation dictionary): writes a detailed line for
  everything the app does, on every tab and in every mode, to `aivoicetools.log`: speech made
  in Speak and through the local API (length, settings, how long it took and how fast), voices
  saved, the voice model loading and on which device, each transcript and Record turning on and
  off, every local API request with its answer and time, and on a call each request, the wait
  for each guest's upload, and every step after the call (Clean Audio on the GPU or the CPU,
  Normalize Loudness with each recording's gain, the multitrack and mono mix, subtitles) with
  each recording's level and how long each step took. **Open File** opens the log in your text
  editor. With the switch off, only errors, warnings and crashes are written: a failed job or
  save, a failed GPU check, a call recording left out or cleaned again on the CPU, and a window
  that could not draw for more than 2 seconds (with the tab, what was busy and the status line
  at the time). The text you speak or transcribe and API keys are never written, and folders are left
  out of file names. The log is in the app's data folder (on a Mac
  `~/Library/Application Support/aiVoiceTools/aivoicetools.log`, on Windows
  `%APPDATA%\aiVoiceTools\data\aivoicetools.log`, on Linux
  `~/.local/share/aiVoiceTools/aivoicetools.log`). It stays one file: lines older than 30 days
  are let go, and once the log passes 1 MB its oldest lines go until it is under 768 KB (whole
  lines only). The `aivoicetools.1.log` that earlier versions kept is deleted.
- **Engine**: the engine threads, the CPU threads for the vocoder (**All**, the default, uses every performance core; or
  choose 1 to that many; choosing reloads the model). **GPU**: the models always run on the best
  GPU (a dedicated card first, then the one with the most memory). They run on the CPU only when
  there is no usable GPU; MOSS-TTS also runs on the CPU when a dedicated GPU has too little memory
  for even its 4-bit model (under 6 GB), and the GPU row says so. A Mac's GPU shares the
  computer's memory, so a Mac always uses it. There is no switch for the CPU. On the CPU, playback
  first gathers a buffer and the Speak tab says "CPU not fast enough for real time - please wait
  for buffer". With several GPUs a list offers **Best GPU** and each one by name; changing it
  reloads the model. The line under it says where the models run. The engine line under the
  title names the GPU and, while it runs on one, "GPU Free:" and its free memory. If the GPU
  fails during a job, the app carries on on the CPU for the rest of the session. More detail is
  under [GPU details and the log](#gpu-details-and-the-log).
- **The order in Sound** is the order they run in (since 0.5.0): High-pass filter, Noise Gate,
  Compression, Normalize speech. High-pass works on the microphone only, calls included; the
  other three only on the speech the app makes, never on a call (a call seat has its own Noise
  Gate and Compression, and the Call tab its own Normalize Loudness).
- **High-pass filter** (first in Sound, on by default at 60 Hz): takes the rumble
  under the frequency in its box (20 to 300 Hz) out of the microphone as it comes in: handling
  noise, air conditioning and desk thumps. It is a gentle 12 dB per octave filter, so speech,
  which starts near 85 Hz, is kept. It covers Record on the Transcribe tab and every seat of a
  call: the host, each guest, the local guest, App Input and Browser Input (what the others hear,
  the seat's meter and its recording). On a call the host's setting is used for every guest;
  with a host on an older version each guest uses its own setting. It never changes speech
  the app makes.
- **Noise Gate** (in Sound, below High-pass filter, on by default): how the quiet between words
  sounds in saved speech (subtitles, text saved with Output: Save, and the local API's WAV
  answers; with Both, or the API's `play`, the file keeps what you heard) and in the local API's
  PCM stream. The model sometimes drops a moment of perfect silence into a pause that otherwise holds
  a soft room tone, which can sound like a noise gate switching. The setting smooths that out
  either way:
  - **On**: the quiet between words fades smoothly to silence. Sound at -40 dBFS and above
    passes untouched (for a soft voice the gate opens lower, 20 dB under the voice's own level,
    so soft syllables pass too); 12 dB below where it opens it has faded out completely, with a
    gradual slope in between. The fade opens 20 ms before a sound and waits 60 ms after one, so the starts and ends
    of words are kept; it opens in about 5 ms and fades out over about 60 ms.
  - **Off**: the soft room tone stays, and any sudden silence inside it (below -80 dBFS, from
    20 ms to 2 s long, with room tone on both sides) is filled with room tone taken from just
    before it (short overlapping grains from random places, so it never repeats on a beat), at the
    level around it, faded in and out over 5 ms.

  The levels are fixed, apart from the opening point following a soft voice down. The local
  API's PCM stream, which cannot look ahead, is gated as it goes, opening at -45 dBFS with the
  same 5 ms opening and 60 ms fade, but like a call's gate it is fully closed 6 dB under that
  level (3 dB under keeps half). Speech the window plays live as it is made is
  left as it is. Saved WAV files are dithered, and each trimmed subtitle
  take fades in and out over 10 ms, so quiet ends never stop abruptly.
- **Compression** (in Sound, below Noise Gate, off by default): a gentle compressor on all
  speech, played and saved alike (typed text, text files, subtitles, the web page and the local
  API, its PCM stream included), and on calls. One switch covers both: it replaced the separate
  Call compression switch, and a computer that had either one on starts with it on.
  - **What it does:** above -24 dBFS, every 2 dB louder comes out only 1 dB louder (2:1). Then
    3 dB of makeup gain brings the whole back up, so speech at about -18 dBFS comes out where
    it went in. A limiter keeps every sample at or below -3 dBFS. It follows the level over
    about 20 ms, turns down within about 10 ms and comes back up over about 150 ms, so it evens
    out loud and soft words without pumping on each syllable. Quiet sound below -24 dBFS is
    only lifted by the 3 dB makeup.
  - **When to use it:** for a steadier, denser sound, as in broadcast or audiobook narration;
    for listening in a noisy place or at low volume; or when a voice swings between loud and
    soft words. Leave it off to keep the voice's natural range.
  - **How it differs from the automatic leveling:** the app always evens out whole pieces of a
    long text, matching each piece to the ones before it (see
    [Speaking text](#speaking-text)). That changes each piece by one fixed amount and leaves the
    speech inside it as it is. Compression works word by word inside every piece as well. It
    runs after the leveling, so with both on, pieces match first and the compressor then
    narrows what is left.
  - **On calls:** the same switch covers every seat of a call this computer hosts. Each
    person's sound is still compressed on its own track (live, and in the multitrack WAV), and
    the host's setting is used for every guest.
- **Format** (on the Speak tab in the **Output** card, under **After making it**: **WAV**,
  **MP3** or **Both**, WAV to start; hidden while Output is **Play**; it replaces MP3 Also, and
  MP3 Also on becomes Both): speech saved from the window (Speak, subtitles) is a WAV, an MP3, or
  both with the same name (`speech-....wav` and `speech-....mp3`). With **MP3** the WAV is made
  first and removed once its MP3 is there (it stays if the MP3 cannot be made). The web page and
  the local API with `save` always keep the WAV (the API names it in `X-Saved-As`) and add the
  MP3 with MP3 or Both. The MP3 is mono, 128 kbit/s; a 32, 44.1 or 48 kHz WAV keeps its
  rate and 24 kHz speech is made at 48 kHz (an exact doubling that keeps every sample); the WAV itself stays 24-bit and is not changed. With **Normalize speech** on, the
  MP3 is made from the normalized WAV. An MP3 that is already there is never replaced, and the
  app needs no other program to make MP3s: the encoder is the app's own. While Output is **Play** no MP3s are made at
  all, not even for the web page or the local API.
- **Normalize speech** (last in Sound, below Compression, off by default; called Normalize saved
  files before 0.5.0): each saved WAV (Speak, subtitles, the web page, and the local API with
  `save`) and each WAV the local API answers with is measured the EBU R128 way and its level
  changed so it lands at -16 LUFS (within about 0.2 LU). The level is raised to the target first;
  then a look-ahead true-peak limiter (about 2 ms ahead, letting go over 80 ms) holds the peaks at
  or under -1 dBTP, and what it takes off is measured and made up. Very quiet speech is turned up
  by at most 24 dB; a file
  with no sound in it is left as it is, and one too short to measure (under 0.4 s) keeps its level
  but still has its peaks held at or under -1 dBTP. It runs last, after Noise Gate and Compression.
  - **The local API's PCM stream** cannot be measured before it is sent, so it gets one steady
    gain from the voice's loudness, learned from that voice's earlier streams (kept in
    `stream-loudness.json` in the voices folder, by voice and Compression setting). A voice with
    no loudness learned yet starts from about -24 LUFS and the gain rides toward the target
    from the last 3 s of speech: up to 5 dB a second over the first 3 s of speech, then never
    faster than 1 dB a second, and never in pauses. A peak limiter after the gain keeps every
    sample at or under -1.5 dBFS (about -1 dBTP). Once the voice is known it lands within about
    1 LU of the target (tested: -16.0); a voice's very first short stream can be off by about
    2 LU while the ride settles.
  - Speech the window plays while it is made is not changed. A request can turn it on or off for
    itself and pick its own loudness with `normalize` and `loudness`.
- **Advanced (Danger)** (off by default): a switch that shows extra
  controls for MOSS-TTS. While it is off they are hidden and speech uses the model's own values;
  the values set are kept for the next time it is turned on. Odd values can make speech garble,
  loop, or stop early, so **Default** beside a control, or **Reset all to the model's values**,
  puts it back. The web page has the same switch and controls.
  - **Language hint**: tells MOSS-TTS the language of the text (English, Chinese, Japanese,
    Korean, German, French, Spanish, Italian, Portuguese or Russian). **Auto**, the default, lets
    it tell from the text. Useful when a text is not English or mixes languages.
  - **Sampling**: how MOSS-TTS picks each next sound. **Audio temperature** (model value 1.7)
    makes the voice livelier and more varied when higher, steadier when lower; **Audio top-p**
    (0.8) and **Audio top-k** (25) limit the choice to the likeliest sounds. **Audio repetition
    penalty** (1, off) makes a sound used in the last 4 seconds less likely again, which can stop a voice that
    loops or stutters; try 1.05 to 1.2. **Text temperature**, **Text top-p** and **Text top-k**
    (1, 1 and 50) do the same for the channel that decides when to keep speaking or stop.
    An audio temperature below 0.5 is allowed, but the control shows a warning: a take can
    stall, with seconds of silence and lost words.
  - Breeze-TTS-2 does not use these values.
- **Model**: **Engine Choice** picks Breeze-TTS-2 or MOSS-TTS-Local 1.5 (the MOSS choice is
  grayed out in builds without the MOSS engine). MOSS-TTS-Local 1.5 is the family of a new
  install (Breeze-TTS-2 on a computer with no GPU, or one too small for MOSS's 4-bit model), and its download starts on the first launch with no click when the disk has room for
  it (otherwise Settings says how much room it needs); a download cut short carries on at the
  next launch. MOSS-TTS 1.5 was removed in 0.4.0; see
  [the move from MOSS-TTS 1.5](#moss-tts-local-15-and-the-move-from-moss-tts-15). With MOSS the
  list shows its three sizes instead, each with its room on disk and Download, Use and Delete:
  **Small (plain 4-bit)**, **Standard (8-bit)** and **Full precision (16-bit)**. Every size,
  and the audio file they share (the codec and the local block), is made on this computer from
  the weights OpenMOSS publishes, with progress and Cancel: the app downloads the
  MOSS-TTS-Local weights (9.1 GB) and, the first time, the MOSS-Audio-Tokenizer-v2 codec
  (8.5 GB), builds the files, and then deletes what it downloaded. A first download therefore
  needs about 22 GB free while it runs and leaves 9.1 GB (Standard) on disk. Small is made from
  a 16-bit or 8-bit backbone already here, with nothing downloaded. Files downloaded by
  versions before 0.5.13 (converted by someone else) hold the same numbers and keep working:
  nothing is downloaded or made again.
  MOSS picks its size by itself: Standard on a GPU with 11 GB of memory or more, Small
  otherwise, and makes that size with no click; the help line above
  the sizes names the GPU's memory and the size picked. Until the picked size is here, a size
  already downloaded goes on speaking. **Download** on another size switches to it once it is
  here, with no Use click; **Use** switches between sizes already downloaded. A saved size is
  always used: a size picked with Use or Download, or one written in the settings file. It stays
  until another is picked, and Use on the size picked for the GPU goes back to picking by itself
  (a size picked by itself is not written to the settings file, so it follows the GPU). When a
  saved size is smaller than the one MOSS would pick for the GPU, it is still used, and the
  Engine line says "use of a larger model may be possible". Full precision is only picked by
  hand. Each time MOSS loads, it checks the
  memory free on the device at that moment: free GPU memory on any GPU (on a Mac, the smaller of
  that and the memory macOS has available), or free memory on the CPU. When the chosen size
  needs more than is free (about 11.2 GB for Full precision, 7.9 GB for Standard, 6.3 GB for
  Small), it loads the largest smaller size that is downloaded and fits (the smallest one
  downloaded when none fits), and the Engine line says so (it always names the size running, as in "MOSS-TTS-Local 1.5 (4-bit)"), for example "using 4-bit due to
  small available VRAM (7.0 GB free)", or RAM on the CPU. On a Mac it says "small available
  memory (9.0 GB available in macOS)": the figure is what macOS had available before the
  model loaded, so it differs from GPU Free, which is Metal's own room for the app. The setting
  stays as it was, so the next load, with more memory free, uses the chosen size again. When
  MOSS picks 4-bit by itself (on the CPU, or on a GPU under 11 GB), the Engine line says that
  too: "using 4-bit: picked for the CPU". A download fetches the backbone and the shared codec file into the models folder's `moss-local`
  folder, and carries on where it stopped. Both families play while they speak: MOSS sometimes opens a piece with room noise before
  the first word; the app drops it (up to 3.5 s) before playing or saving. MOSS hands
  out its sound from the first few frames on, and playback starts once enough has gathered that
  it does not run dry. A MOSS voice that has to hold (a saved voice, a
  cloned clip, or the later pieces of a long text) speaks from a reference clip's codes, which
  keep the voice across texts and lengths; every saved voice plays on
  either model (see below). **Engine threads** and the **GPU** row apply to MOSS as well. Every saved and designed voice records the family, engine and weights it was
  made with: hover over its name in the Voices tab to see them. An orange ⚠ beside it means the
  model in use differs. It only tells you the voice may sound different; the voice still plays,
  and its tooltip says how it speaks:
  - A **designed** voice kept before 0.2.78 and not saved as a clone yet does not play with the
    other family, because its description and seed there would be another voice: Try it and
    Generate say which model to choose. When that model loads, the voice is saved as a clone of
    itself and then plays with every model.
  - A **saved** voice (a clone, or a voice saved from a take) made with the other family speaks
    as a clone of a short clip of it that the app keeps beside the voice (made when the voice is
    saved, or for a voice saved before 0.2.72, the first time it plays with its own family).
  - Either kind made with the same family but another engine or other weights speaks, and may
    sound a little different.
  - While speech is being made, the model choices in Settings are grayed, so a change cannot
    stop it; they come back when it is done.
  - A voice saved before this was recorded is taken to be of the family its codes belong to
    (Breeze-TTS-2 or MOSS-TTS 1.5), and warns the same way when that family is not in use; a
    MOSS-TTS 1.5 voice moves to MOSS-TTS-Local as described under
    [the move from MOSS-TTS 1.5](#moss-tts-local-15-and-the-move-from-moss-tts-15). Then **HQ8-bit**, then one list of the models Hugging Face has: the model in use, this
  computer's default, then the rest most downloaded first: every Breeze-TTS-2 model on Hugging
  Face that the engines here can play (MLX folders tagged Breeze-TTS and MLX with the right files
  and a config built like Breeze-TTS-2's: the same layer counts, sizes, vocabularies and
  codebooks, apart from its quantization; and GGUF files from any repository named "breeze-tts"
  whose header says Breeze-TTS-2). A downloaded model that still fails to load says "Cannot play
  on this engine" with the reason, until it loads or is deleted. Each row names the precision,
  the size and the publisher, such as "16-bit · 6.3 GB · HoppouAI" (a 16-bit file always says
  16-bit), with Download, Use and Delete; click Download, then Use when it has finished. While
  the **HQ8-bit** switch is on, an "HQ8-bit · 5.6 GB in memory · aiVoiceTools Gen" row comes first and the
  others move down one. It is the 16-bit download it is made from, with its depth decoder (and,
  on the C++ engine, its two embedding tables) made 8-bit as it loads, so it shows the memory the
  loaded model takes, read from the files; before the 16-bit file is downloaded it says "from
  6.3 GB download". Each row's Use picks exactly that model; each row's Use picks exactly that model. A file has one row: when
  Hugging Face has a newer revision of the file in use, its row says so and offers **Update**
  (then **Use newer** once it is downloaded). Models the app makes itself (HQ8-bit, MOSS Small and Full precision)
  show "aiVoiceTools Gen" as their source.
  **Use** stops whatever is running and loads the model, so only one engine is ever in memory; while
  it loads, Generate is grayed and the local API's speech answers 503. **HQ8-bit** applies to any
  HQ16-bit model on either engine. Full precision (16-bit) is the original quality; 8-bit is about half its size; 6-bit sits between 8-bit and 4-bit; 4-bit suits
  Macs with less memory. **Engine threads** and the **GPU** row show only while a GGUF model is in use.
- **Call**: **Use my own port** (off by default): Host (and Wait for host) always listens on the
  **Call port** below (1024 to 65535, UDP, default 7171; a port already in your settings is kept)
  and asks the router (UPnP, then PCP, then NAT-PMP) to open that exact port while hosting. If the
  router can't, the port is still given out as it is, so a forwarding rule you set up for it on
  the router works. Off, Host uses port 7171, or a new random port when 7171 is in use on this
  computer, and asks the router to open it while hosting; if another computer already holds that
  outside port, the router picks a free one, the address shown uses it, and the card says so. The call port is
  separate from the local API's port: it takes calls from any address, carries only call
  traffic, and has no web page.
  **File Cleanup** (off by default): after each recording this computer hosts, keeps only its
  main files and deletes the rest of the take's files, once everything is saved (see the Host a
  call switches above for which files). As a remote guest, deletes its own recording and its
  copy of the call, then their folder, once the host confirms it saved the recording.
- **License**: when the model license was accepted, and a link to it.
- **About**: version, build and commit; **Last Measured TTS Speed** (how many times faster than real time the last finished speech of 3 s or more was made, with the engine, GPU or CPU and the time; "Not measured yet" after the app starts); and **Read the full guide online**, which opens this guide in your web browser.

## Speaking a text file

Any other `.txt` opened with **Use File** is read straight through and saved as one WAV under its
own name. It has no cues and no fitting, so Timing stays on Natural; nothing is written beside it.

- Without voice tags, the whole file is one voice: the one chosen now.
- With tags, it works like typed text: definitions such as `[voice1=7]` or `[voice1=Calm narrator]`
  go at the very start, and `[voice1]` changes the voice until the next tag. Text before the first
  tag uses the voice chosen now, and the voice never changes without a tag. Names in other brackets,
  such as `[John]`, are spoken; speakers are found only in an .srt.
- A `.txt` with readable timecodes (`00:00:01,000 --> 00:00:02,000`) is read as a `.voices.txt`:
  cues with Timing, its tags honored, the voice chosen now where there are none, and nothing written
  beside it.
- An empty file, a file with only definitions, or a tag mistake (with its line) is refused when it
  opens. A definition naming no known voice stops at Generate, with its tag and line.

The web page takes the same files through `/v1/page/subtitles/open` and `/v1/page/subtitles/speak`.

## Saved files

WAV files (mono, 24-bit; 24 kHz, or 48 kHz with MOSS-TTS-Local 1.5) go to `~/Music/aiVoiceTools` unless you choose another folder in
Settings. **Open folder** shows them in Finder (File Explorer on Windows, the file manager on Linux). After a run that saved a file, **Reveal in Finder** (**Show in File Explorer** on Windows, **Show in folder** on Linux) shows it.

Text and the local API save as `speech-<date>-<time>.wav`; subtitles take the .srt's name
(`meeting.wav`, or `meeting-fit.wav` with Fit to timing). A saved file never replaces another: if
the name is taken, `-2`, `-3`, ... is added (`meeting-fit-2.wav`, with `meeting-fit-2.fit.txt`).
Re-creating a `.voices.txt` keeps the old one and writes `<name>-2.voices.txt`.

The window opens where it was when you last closed it, at the same size. If that place is no longer on a screen (a monitor unplugged), it opens in the middle of the screen.

## The web page

While the Local API is on, the whole app is also a web page at <http://127.0.0.1:8765/> (or your
port), in any browser on this computer. Open it from the link on the **API** tab: the link carries
a key that is new each time the app starts, and the page's controls need it. The page keeps the key
for its browser tab; a page opened by typing the address says it needs a key. It has the same tabs and controls as the window, and they share
one set of settings: a change on either side shows on the other.

- **Speak**: Text or Subtitles, the voice (Voice design or Saved voice, preset, description, seed
  with Random and Save), strictness, max length, speed and output. Play plays in the
  browser; Save writes the WAV to the Mac's save folder and offers it as a download. Subtitles and text files are
  uploaded from the browser (up to 2 MB); the speakers table, cue list, Timing and Output work as in
  the window (the page always saves the file on the Mac so it can be downloaded), and the `.voices.txt`, the WAV and its `.fit.txt` can be
  downloaded.
- **Voices** with Find a voice by seed (only the start of a long clip is uploaded) and **Settings**
  (the save folder and port are shown; they are chosen in the window). Turning the local API off
  from the page asks first, since the page goes away with it.

The page talks to the app only through JSON requests to the same address, with its key. It sends file
contents, never paths on the Mac, and can fetch only files in the app's own save and upload
folders. Requests from other web pages are refused.

## Where things are kept

- Settings: `~/Library/Application Support/aiVoiceTools/settings.toml`
- Models: `~/Library/Application Support/aiVoiceTools/models`
- The local API's program key, while the Local API is on:
  `~/Library/Application Support/aiVoiceTools/api-key.txt` (see
  [Keys for the local API](#keys-for-the-local-api))
- The LiveStream password, once typed:
  `~/Library/Application Support/aiVoiceTools/livestream-password.txt`, readable by you only
  (see [LiveStream to an Icecast server](#livestream-to-an-icecast-server))

To remove the app completely, delete it from Applications and delete the
`~/Library/Application Support/aiVoiceTools` folder.

## Advanced topics

### Voice file formats

This is for anyone writing another app that reads or writes aiVoiceTools voices.

**The `.aivoice` file (an exported voice)**

An `.aivoice` file holds, in this order:

1. 8 bytes: `AIVOICE` followed by a zero byte.
2. 4 bytes: the length of the header in bytes, as an unsigned little-endian 32-bit number (at most
   1 MiB).
3. The header: UTF-8 JSON, described below.
4. The take codes: `codes_byte_count` bytes. Files exported since 0.2.72 have none (0 bytes).
   Older files carry the model's own encoded take here; another app should skip it.
5. Each clip in turn, in the header's `clips` order, each exactly its `byte_count` bytes long: a
   complete WAV file, mono, 24,000 Hz, signed PCM: 24-bit in files exported since 0.3.21,
   16-bit in older ones. The app reads both (and 32-bit float), so older files still open.

The whole file is at most 64 MiB, and a clip at most 45 seconds.

The header's fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `format` | number | The file format version, now `1`. A reader should refuse a higher number than it knows. |
| `name` | text | The voice's name. |
| `app_version` | text | The aiVoiceTools version that wrote it, for example `0.2.78`. |
| `origin` | object | What made the clips: `family` (`"breeze"`, `"moss"` or `"moss-local"`), `engine` (`"mlx"`, `"gguf"`, `"moss"` or `"moss-local"`) and `weights` (the model file, or the MLX repository). For MOSS-TTS-Local 1.5, `family` and `engine` are `"moss-local"` and the weights name the size: `moss-tts-local-1.5-bf16.gguf` (16-bit), `moss-tts-local-1.5-q8_0.gguf` (8-bit) or `moss-tts-local-1.5-q4_k_m.gguf` (4-bit). Files made with MOSS-TTS 1.5 (removed in 0.4.0) say `"moss"` and name `moss-tts-1.5` files; they import on any engine from their clips. |
| `seed` | number or null | The seed the voice was designed from, when it was. Shown only; an import does not use it. |
| `designed` | object or null | For a voice exported while it was a designed voice: `instruction` (its description), `seed` and `strictness`. Shown only. |
| `codes_byte_count` | number | The length of the take codes (part 4). |
| `clips` | list | One entry per clip: `script` (`"short"` or `"long"`), `transcript` (exactly the words the clip says) and `byte_count` (the WAV file's length). |
| `made_on` | object or null | The computer it was exported on: `os`, `arch`, `backend` (`"Metal"`, `"CUDA"`, `"Vulkan"`, `"MLX"` or `"CPU"`, or null), `engine_shown` (the engine as the app named it), `gpu_chosen` and `gpu_used` (or null). Missing in files from before 0.2.54. |

The `short` script is the sentence used everywhere a voice is saved: it holds every sound of
English, and reads in about 11 seconds. The `long` script starts with the same words and goes
on, about 33 seconds. A voice saved since 0.2.78 exports only its `short` clip, as it was saved;
other exports carry both.

**To read one:** check the 8 bytes, read the length and the header, refuse a `format` above 1,
skip `codes_byte_count` bytes, then read each clip by its `byte_count`. Clone the voice from a
clip and its `transcript`; aiVoiceTools uses the short clip, or the long one when a file has no
short clip (MOSS-TTS clones from at most 20 seconds).

**To write one:** write the parts in the order above with `format` 1, `codes_byte_count` 0, and
at least one clip (`"short"`, with its exact words). Fields an app does not know (`seed`,
`designed`, `made_on`) can be null. aiVoiceTools imports any such file.

**Saved voices in the voices folder**

Each saved voice is `<name>.breeze` in the voices folder (on a Mac
`~/Library/Application Support/aiVoiceTools/voices`). That file holds the model's own encoded
codes and is read only by aiVoiceTools. Beside it, two files keep the clip the voice was saved
from, which is what another app can use:

- `<name>.breeze.clip.wav`: the clip, mono, 24,000 Hz.
- `<name>.breeze.clip.txt`: exactly the words it says, in UTF-8.

A name is 1 to 64 letters, digits, `-` and `_`, with single spaces between words.

### Text restrictions

Before any text goes to a voice model (typed text, text files, subtitles and the Local API, with
either model family), the app keeps only what reads well. Odd symbols can make a model lose its
place, repeat a phrase or keep talking after the text has ended. The text box keeps what you
typed; the status line says how many characters were not read.

**Kept**

- Letters in any language, digits, spaces and line breaks.
- Normal punctuation: `. , ! ? ; : ' " - ( )`, curly quotes and dashes, `« » „ ¿ ¡`, and a `+`
  or `−` sign before a number.
- Joining marks inside words (Persian, Indic scripts) and a middle dot inside a word (`l·l`).
- The symbols `$ # % & @ /`, currency signs (`€ £ ¥` and others) and `°`.
- Tags in square brackets such as `[sigh]` (one to eight letters).

Quotation marks shape how a sentence is phrased; they are never spoken.

**Not read**

- Emoji, and symbols such as `= < > ^ * ~ | \ { } _ ` + ± × ÷` outside short math (below).
- Emoticons such as `:)`, `:-(`, `;)`, `:D`, `:P`, `XD` and `<3`, also right after a word
  (`great:)`).
- Words in square brackets too long to be a tag (more than eight letters, such as
  `[laughing loudly]`).
- Invisible and control characters.

**Punctuation next to other punctuation** is read only in these combinations; any other run
of marks (such as `),;`, `--->` or `!?.`) is not read at all:

| Combination | Example | Read as |
|---|---|---|
| Ellipsis: two or more dots, or `…` | `wait... no` · `checking..` | a half-second pause, the same as `[pause]` (see [Pace and pauses](#pace-and-pauses)) |
| `!` or `?` repeated | `no!!!` · `why??` | one mark |
| `?!` or `!?` | `what?!?!` | `?!` |
| An ellipsis with `?` or `!`, either way round | `Really...?` · `What?!...` | as written |
| Closing quote or bracket beside `. , ! ? ; :` | `."` · `),` · `"no";` · `"Why?", he` | as written |
| Nested quotes | `'yes.'"` | as written |
| An abbreviation's dot before `,` or `.` | `U.S.,` · `e.g.,` · `etc..` | as written (`etc..` as `etc.`) |
| A dash (`--`, `–`, `—` or `-`) beside quotes or brackets | `now--later` · `"no"—twice` · `— (not long) —` | a dash |
| Opening bracket or quote after punctuation | `, (see` · `: "Hi` | as written |

**Math.** A run of numbers and math symbols (`+ - * × / ÷ = ^ ! ( ) < >`) with a symbol between
two numbers is read as words when it has 4 symbols or fewer (brackets count): `3+9/9*24` is
read "3 plus 9 divided by 9 times 24". With more than 4 symbols, as in `(24/95^8)/(9!*3)`, it
is not read at all.

| Symbol | Read as |
|---|---|
| `+` | plus |
| `-` | minus |
| `*` `×` | times |
| `/` `÷` | divided by |
| `=` | equals |
| `^` | to the power of |
| `!` right after a number, inside math | factorial |
| `<` · `>` | is less than · is greater than |
| `( )` | not read (they still count toward the 4) |

**Everyday numbers are read as written**: a run whose only symbols are `-` and `/` (dates
such as `11/09/2026`, ranges such as `9-5`, phone numbers such as `555-1234`, fractions such
as `1/2`); times such as `10:30`, prices such as `$4.99`, `50%` and `#1`; and numbers with a
comma every three digits, such as `$100,000,000,000,000.0`. A signed number in brackets after another
number, such as `500 (+12%)`, is read as written, not as math.

A text with nothing left to read (only emoji or symbols, say) is not spoken; the status line
says why.

### Local API for other apps

Turn on **Local API** at the top of the **API** tab to let other apps on this computer ask for
speech; the port (1024 to 65535) is on the same card, with a link to the web page while it
listens. It listens on
`127.0.0.1` only, so only apps on this computer can reach it; web pages from elsewhere cannot use it.
The port is 8765 by default; type another from 1024 to 65535 (it applies when you finish typing).
The API starts once the voice model has loaded. While a model reloads it keeps listening and the
web page keeps working; speech answers 503 until the new model is ready. A port another app holds
shows the reason under the setting; turn the switch off and on, or type another port, to try again.

The calls for speech, speech to text and Record (LiveChat) need no key. The web page's own calls
need a key that is new each time the app starts; see [Keys for the local API](#keys-for-the-local-api).

The full reference, with every call, `curl` and Python examples, setup on a headless Linux
machine and the voice file formats, is the [aiVoiceTools API Manual](aiVoiceTools-API-Manual.md).

The app also describes its own API. `GET /openapi.json` answers an OpenAPI 3.1 description of every
call, with its fields, limits, examples and answers, so another app can read it and know how to use
the API. <http://127.0.0.1:8765/docs> shows the same description as a page in your browser, with a
`curl` example for each call. Both come from the app itself and need no internet connection.

Speech is made one request at a time, so two renders never share the GPU's memory. A request that
comes while another is speaking (from the API, the web page or this window) waits in line and
starts when the one before it ends; its answer begins then. Up to 4 requests are answered at once;
a fifth gets 429 (busy) until one is done.

Live transcription for an AI agent: it connects once and gets each phrase you say as soon as it
is written down, while Record is on (see [Record stream](#record-stream-livechat)):

```
curl -sN "http://127.0.0.1:8765/v1/audio/live?follow=true"
```

Speech, as a WAV file:

```
curl -s -X POST http://127.0.0.1:8765/v1/audio/speech -H 'Content-Type: application/json' -d '{"input":"Hello from another app.","response_format":"wav"}' -o hello.wav
```

The JSON body:

| Field | Meaning |
| --- | --- |
| `input` | The text to speak (required); voice tags work here too. |
| `instruction` | The voice description; the app's when left out. Not used with a saved voice or a clip. |
| `seed` | 0 to 4294967295; the app's when left out. Not used with a saved or designed voice, or a clip. |
| `voice` | A preset or saved voice by name, or `designed:<name>` for a designed voice, from `GET /v1/voices`. A preset brings its description, a designed voice its description, seed and strictness, whatever the request sends. With Supertonic 3 (CPU Only), one of its built-in voices (`Female 1`-`Female 5`, `Male 1`-`Male 5`); see [Supertonic 3](#supertonic-3-cpu-only-no-gpu-needed). |
| `ref_audio_path` | A clip on this computer to clone (WAV, MP3, FLAC or Ogg Vorbis, any length; its dead air is removed and the first 30 s of the rest are used, ending at a pause); with `ref_text`, a clip with more than 30 s of speech (20 s with MOSS-TTS) is refused, since its words would not match the part used. |
| `ref_text` | The exact words spoken in the part used. Leave it out, with a Transcribe model downloaded, and the app writes the words down itself and ends the clip after the last whole word within 30 s (20 s with MOSS-TTS). |
| `max_frames` | The most frames (80 ms each) per piece, 1 to 1500; the app's Max length when left out (Auto estimates from the text). |
| `target_seconds` | Fixed length (MOSS-TTS only), 1 to 600: the speech fills this many seconds (see [Fixed length](#fixed-length-moss-tts)). With Breeze-TTS-2, or with a `speed` other than 1, the request is refused with 400. The answer's `X-Natural-Seconds` header gives the text's natural length, and `X-Length-Warning` says when the text is too long or too short for the time. `POST /v1/audio/length` with `input` and `target_seconds` answers the same without speaking. |
| `speed` | 0.5 to 2.0; 1.0 when left out. |
| `cfg_scale` | Strictness, 0 to 100; 1 turns it off; the app's when left out. Not used with a saved or designed voice or a clip. |
| `response_format` | `pcm` (the default): raw 24 kHz mono little-endian samples, streamed as they are made (always 24 kHz, since raw samples carry no rate: MOSS-TTS-Local's 48 kHz sound is resampled as it streams). `wav`: one WAV file at the engine's rate (24 kHz, or 48 kHz with MOSS-TTS-Local 1.5). |
| `sample_bits` | `24` (the default) or `16`: the size of each sample in a `pcm` answer. A `wav` answer and the files the app saves are always 24-bit. The `X-Sample-Bits` header says which was sent. |
| `play` | `true` also plays the speech on this computer. |
| `save` | `true` also saves a WAV in the save folder (and an MP3 copy next to it while **Format** is MP3 or Both). |
| `whole` | `true` makes a `pcm` answer like a saved file, for a caller that does not play it as it comes: whole pieces, and the Noise Gate setting applies. |
| `normalize` | `true` brings a `wav` answer and any saved file (and its MP3) to the same loudness (EBU R128, true peak at or under -1 dBTP), and gives a `pcm` stream a steady gain from the voice's learned loudness (within about 1 LU, see **Normalize speech**); `false` leaves them as made. When left out, **Normalize speech** (Settings > Sound) decides. |
| `loudness` | The loudness to normalize to, in LUFS: -16 when left out, kept between -30 and -9 (for example `-14` for video). Sending it turns `normalize` on unless the request sets `normalize` to `false`. The `X-Normalized-Gain-dB` header says how much the `wav` answer was turned up or down. |
| `program` | The one-word name of your program (1 to 32 letters, digits, `-` and `_`, such as `Reader` or `my_tool`), shown in the **API** tab instead of "app". Send it on every request. |
| `language` | MOSS-TTS only: a language hint, one of `en`, `zh`, `ja`, `ko`, `de`, `fr`, `es`, `it`, `pt`, `ru`, or its English name (`German`); `auto` or empty means no hint. |
| `audio_temperature`, `audio_top_p`, `audio_top_k`, `audio_repetition_penalty`, `text_temperature`, `text_top_p`, `text_top_k` | MOSS-TTS only: sampling, as under **Advanced (Danger)** in [Settings](#settings). Temperatures 0 to 3, top-p 0.01 to 1, top-k 0 to 1024, repetition penalty 1 to 2. They may also be sent inside a `sampling` object; a field at the top level wins. |

A sampling or language field left out takes the window's value while Advanced (Danger)
is on, and the model's own value otherwise.

A request without `voice` uses the Voice design fields, whatever Voice source says. Speech comes
from the model in use (HQ8-bit included). A `wav` answer that does not `play` follows the Noise
Gate setting; a `pcm` stream is gated as it goes (see **Noise Gate** in [Settings](#settings)).
`GET /v1/voices` lists the voices. Requests are answered one at a time, after any speech the
window is making.

A request with no body (a `GET`) names its program in the `X-Program` header instead, with the
same one-word name; any request may. A name that is not one word is refused with 400.

`save` answers with the saved file's name in the `X-Saved-As` header. Files are never replaced: a
taken name gets `-2`, `-3` and so on.

A `wav` answer also says how long it took: `X-Audio-Seconds` and `X-Audio-Frames` (80 ms each)
give the speech's length, `X-First-Audio-Seconds` the seconds until its first sound was made, and
`X-Generate-Seconds` the seconds until it was all made, both counted from when the request
reached the speech engine (a wait for speech ahead of it included). A `pcm` answer sends its
headers before the speech is made, so it has none of these. Either answer carries
`X-Tuning-Warning` when an allowed value can spoil the take (an `audio_temperature` below 0.5).

`keep_take` (the page's Find a voice by seed uses it) with `"response_format": "wav"` keeps the take for
Save and answers with its id in the `X-Take-Id` header.

Errors answer with JSON `{"error": "..."}`: 400 for a bad body or an unknown voice, 403 for a
caller from elsewhere, 415 when the body is not `application/json`, 429 when too many requests
are waiting, 500 when speech cannot be saved or played, 503 while the model loads or a book is
being made (see below). A `pcm` answer
has begun before its speech is made, so a failure after that only ends the stream early, and a
file named in `X-Saved-As` may not be there.

#### Speech to text

The API also writes speech down, in the form other apps already send: a multipart form with the
audio as `file` (WAV, MP3, FLAC or Ogg Vorbis, up to 512 MB and three hours).

```
curl -s http://127.0.0.1:8765/v1/audio/transcriptions -F file=@talk.mp3 -F response_format=srt -o talk.srt
```

`POST /v1/audio/translations` takes the same form and writes the speech in English. Only Large v3
Translate translates, so a translation needs it downloaded (409 otherwise).

| Field | Meaning |
| --- | --- |
| `file` | The audio (required), with its file name, whose extension says how to read it. |
| `model` | **Recommended: `cohere-2b`** (Cohere 2B (Best English), the default; leaving `model` out uses it too). Accepted: `CohereLabs/cohere-transcribe-2.0`, `CohereLabs/cohere-transcribe-2.0-nano`, `nvidia/parakeet-tdt-0.6b-v3` or `openai/whisper-large-v3`, or a short name: `cohere-2b`, `cohere-nano`, `parakeet` or `large-v3`. The model must be downloaded on this computer. Anything else uses the Transcribe tab's **Speech model** (Cohere 2B unless another is chosen; Cohere Nano until 2B is downloaded): `whisper-1`, and the models no longer offered (`turbo`, `large-v3-turbo`, `openai/whisper-large-v3-turbo`, `small`, `base`), so an older program still gets its transcript. A Cohere model hands bg, cs, da, et, fi, hr, hu, lt, lv, mt, ro, ru, sk, sl, sv and uk to Parakeet 0.6B v3 (Fast Non-English) when it is downloaded, and other languages it does not write, and translations, to Whisper Large v3 (Translate to English) when it is downloaded. |
| `language` | A language code such as `en`; detected when left out (the Transcribe tab's choice does not apply). Not used for a translation. |
| `prompt` | Words likely to come up, such as names, given to the model as earlier text. |
| `response_format` | `json` (the default): `{"text": "..."}`. `verbose_json`: the task, the language code, the length, each segment with its times and scores, and, with word timings, every word with its times under `words`. `text`: one segment per line. `srt` or `vtt`: subtitles. |
| `temperature` | 0 to 1. 0 (the default) tries warmer guesses only when a window fails its checks; another value is the one used. |
| `timestamp_granularities[]` | `word` turns on word timings. |
| `word_timings` | `true` or `false`; when left out, on, as the Transcribe tab has it. Word timings make subtitles follow the speech more closely. |
| `speakers` | `off` (the default, or `false`), `auto` (or `true`), or a count from 2 to 8, which turns on word timings: tells voices apart and tags subtitles `[voice1]`, `[voice2]` (`<v voice1>` in VTT); `verbose_json` gives each segment and word a `speaker` number, and on `auto`, `speaker_join_costs` (the last joins of voices as [whole cost, cost per frame], the one that left one voice first) for tuning. |
| `normalize` | `true` or `false`; when left out, as **Normalize before transcribing** is set (off by default). Brings the audio to -16 LUFS (EBU R128) before it is written down. |
| `cleanup` | `true` or `false`; when left out, as **Settings > General > Clean up transcripts** is set (on by default). Keeps a phrase said 3 or more times in a row once, takes out filler sounds (uh, um, hmm), keeps a doubled short word once and puts all-capital text in sentence case; word timings and subtitles follow the words left. `false` gives exactly what the model heard. |

`GET /v1/stt/models` lists the models (each with its `engine`, `whisper`, `cohere` or `parakeet`, and whether
it `translates`), whether each is downloaded, the recommended model (`recommended`: always Cohere 2B), the model used when nothing is chosen (`default`:
Cohere 2B, else one already downloaded, Cohere Nano first), the model a request that names none uses now
(`in_use`: the Transcribe tab's **Speech model**), the model loaded now, the language codes, and the codes Cohere and Parakeet write (`cohere_languages`, `parakeet_languages`). A model must be downloaded first (on the
Transcribe tab). Errors answer like speech: 400 for a bad form or audio that cannot be read, 409
when the model is not downloaded or cannot translate, or when the web page's Stop ended it, 413
when the audio is too large, 415 when the body is not a multipart form, 429 when two transcripts
are already waiting, 500 when the engine fails, 503 when speech to text is not available or a
book is being made.
Transcripts are made one at a time, the window's and the API's in the order asked. The model loads on the first request (a few seconds) and stays
loaded.

#### Busy while a book is made

While the **Audiobook** tab is making a book, from **Make** until its last file is written or
**Stop** (the pauses between chapters included), the book has the voice model and speech to text
to itself. Speech, transcripts, translations, `/v1/listen` and the web page's voice, subtitle and
model calls answer **503 at once** with the header `Retry-After: 60` and
`{"error": "Busy: the Audiobook tab is making a book...", "busy": "audiobook", "retry_after": 60}`,
instead of waiting in line. `GET /v1/voices`, `/v1/stt/models`, `/v1/app/state` and
`/openapi.json` still answer. Ask again after `Retry-After` seconds.

#### Listening to Record (LiveChat)

The app's **Record** button was called LiveChat before 0.3.5; the API keeps that name in its paths and messages (`/v1/listen`, `/v1/audio/live`, `/v1/page/live`), so programs written for it keep working.

While Record is on (on the Transcribe tab), a program asks for the next thing you say with
`GET /v1/listen`, naming itself in the `X-Program` header. The call waits until you finish a
phrase and answers it; with no speech before `timeout` seconds (60 when left out, 3600 at
most) it answers 204 with no body, and the program asks again:

```
curl -s -H "X-Program: MyBot" "http://127.0.0.1:8765/v1/listen?timeout=600"
```

```
{"text":"Hello, can you hear me?","final":true,"started_at":"2026-11-11T18:40:02.120-06:00","ended_at":"2026-11-11T18:40:04.900-06:00"}
```

Each call answers one phrase. Phrases you say between calls wait in order, and the next call
answers the oldest. The first program to call is on the call; another program gets 409 with
`{"busy": true, "on_call": "MyBot", "since": "..."}` until the call ends. It ends with
`POST /v1/listen/hangup` (same `X-Program`), after 30 seconds without a call, when **End call**
is clicked, or when Record is turned off. While a call lasts, speech with `"play": true` from
any other program gets the same 409. 409 also means Record is off; 400 means the program did
not name itself.

To answer quickly, the program on the call can send its reply one sentence at a time, each as
its own `POST /v1/audio/speech` with `"play": true`, as soon as it has the sentence. Speech
played through the API is heard one request after another, in the order sent, so the sentences
play back to back without overlapping. For the program on the call, playback starts at the first
sound made instead of gathering a few seconds first (`"play_without_lead": false` turns that
off; any other program can turn it on with `true`).

#### Record stream (LiveChat)

An app, such as an AI agent, can get what you say the moment each phrase is written down, as
Server-Sent Events, one per event (this does not join the call and takes nothing from it):

```
curl -sN http://127.0.0.1:8765/v1/audio/live
```

```
data: {"type":"final","seq":1,"phrase":1,"text":"Hello, can you hear me?","start":3.42,"end":5.1}
```

`start` and `end` are seconds from when Record was turned on; `seq` counts the events. Add
`?partials=true` to also get `partial` events: the phrase being said, so far, sent again as it
grows (as often as the model keeps up, at most once a second), with the same `phrase` number as
the `final` that replaces it. Partial transcripts are made only while a listener asks for them.
When Record is turned off, a last event `{"type":"ended","reason":"..."}` ends the stream. A
comment line (`: keep-alive`) goes out after 5 seconds without events. The stream goes to one app
at a time: the first to connect has it, and any other gets 409 ("The LiveChat stream is in use")
until that app disconnects (its place frees within about 5 seconds). 409 also means Record is
off.

For an AI agent that should get what you say live, add `?follow=true`: it connects before
Record is on and stays connected:

```
curl -sN "http://127.0.0.1:8765/v1/audio/live?follow=true"
```

The stream then starts with `{"type":"on",...}` or `{"type":"off",...}`, and instead of ending
when Record is turned off it sends `off`, then `on` when it is turned on again, so an agent can
stay connected all day and hear you whenever Record is on. Following never turns Record on;
only you do, on the Transcribe tab or the web page. Only one program at a time gets the stream,
and only programs on this computer can connect, while the local API is on. The API tab's **Mic is
on** light and the listener count beside Record show when the microphone is heard and whether an
app is listening.

`GET /v1/audio/live/status` says whether Record is on, the microphone, how many listen and the
phrases so far (with `?microphones=true`, also the microphones there are).

#### Seeing API use

![The API tab](docs/screenshots/api.png)

Every light sits on the status line at the bottom of the window (and of the web page), on every
tab. When the window is too narrow for all of it, the lights move to a second line.

- **Mic**: first on the line, ahead of the status. Green **Mic is on** while Record hears an
  input or a call has the microphone open (any app listening through the API hears it too);
  **Mic is off** otherwise.
- **Record**: red while Record listens (click it to open the Transcribe tab). During a call it
  shows only while Record listens, beside **Call Record**.
- **Call Record**: shows during a call. Green and blinking twice a second (**Recording call**)
  while the call is being recorded, on the host and on every guest; dim otherwise.
- **Busy**: gray, then green and blinking from a recording's **Stop** until its last file is
  made (the recordings gathered, Clean Audio, the multitrack, mono and MP3 files, and the last
  subtitles). Keep the computer on until it goes gray. Hover over it for the step running now.
- **GPU**: green and **GPU in use** while the app makes speech or writes words down (Generate,
  Record, the Transcribe tab, a clip's words on the Voices tab, call subtitles, the web page or
  the API); **CPU in use** when that work runs on the CPU; otherwise **GPU idle**.
- **API**: green while a request is being answered, with **API in use by another app** (or **by
  the web page**) and the endpoint, then **API used N s ago** for 10 seconds after; otherwise
  **API on, idle**, or **API off**. It is red whenever the API cannot do its work, with the reason
  (hover for more): **API paused during call** while you host or join a call (speech and
  transcription requests get 409 until the call ends), **API speech unavailable** while the voice
  model is missing, downloading or failed to load (speech gets 503). Click it to open
  the **API** tab. Turning on **Host**, or pressing **Call Remote**, while an API request is
  making speech or writing words down shows **Finishing an API request first…**; the call opens
  once that request ends, or after 30 seconds at most.

The first light, before the status text, is green when ready, orange while speech is being
made (by **Play** or through the Local API, from another app or the web page), yellow while the
voice model loads, red when no speech can be made, and gray while the model downloads. While speech is made through the Local API (another app's or the web
page's) and the window is not busy with its own or showing a problem, the window's status line
reads **Generating API Speech (GPU in use)**, or **(CPU
in use)** when speech runs on the CPU, and goes back to what it said before once that speech ends.

The **API** tab lists each request as it happens, newest first: the time, who sent it (the
program's own name when it gives one, else "app" or "web page"), the method and endpoint, the status (red for an error), the **Server time**
(from when the app read the request to its last byte, counting up in green while it runs; with
`play`, until the sound ends; the caller's own timing also counts the connection and reading the
answer), and the start of the text to speak. The page's own
files and its background refreshes are not listed. Requests refused because they did not come
from this computer show as 403. The last 200 requests are kept until the app
quits; **Clear** empties the list. The **Local API** switch at the top of the tab turns the API on
and off. The web page has the same line, tab and switch;
turning the API off from the page asks first, because the page itself is served by the API. While
the API is off (or the app is closed) the page says **API off, disconnected**, and it reconnects
by itself once the API is turned on again in the window.

### MCP server and ElevenLabs-compatible API

While the Local API is on, the same port also answers two other kinds of programs. Both reach the
app only from this computer (127.0.0.1), and both go through the regular calls above, so they
follow the same rules: speech is refused with 409 during a call, and each request shows in the
**API** tab (an MCP tool shows twice: once as `POST /mcp` and once as the call it made).

**MCP server for agents.** Add `http://127.0.0.1:8765/mcp` to an agent as a Streamable HTTP MCP
server (use your port if you changed it). For example, in Claude Code:

```
claude mcp add --transport http aivoicetools http://127.0.0.1:8765/mcp
```

The tools:

| Tool | What it does | Fields (* = needed) |
|------|--------------|---------------------|
| `speak` | Speaks text and saves a WAV in the save folder; answers its path and length in seconds. Voice tags and pace and pause tags work. | `text`*, `voice`, `instruction`, `seed`, `speed` (0.5 to 2), `play`, `agent` |
| `list_voices` | The voices `speak` can use, the app's defaults, and each agent's voice. | none |
| `transcribe` | Writes down an audio file on this computer (WAV, MP3, FLAC, Ogg Vorbis, up to 512 MB), or translates it to English. Needs the program key. | `path`*, `language`, `translate`, `format` (`text`, `json`, `verbose_json`, `srt`, `vtt`), `speakers`, `agent` |
| `listen` | Waits for the next phrase Record hears and answers its text. One agent at a time is on the line. | `timeout` (1 to 3600 s, 60 by default), `agent` |
| `design_voice` | Makes a voice from a description and seed and speaks a line in it (a WAV path). With no seed, a new random one each time, named in the answer. | `instruction`*, `seed`, `text`, `agent` |
| `save_voice` | Keeps a voice: a description with its seed, or a clip on this computer with its exact transcript and a name. Needs the program key. | `instruction` + `seed`, or `clip_path` + `transcript` + `name`; `agent` |
| `check_health` | The version, whether speech can be made now (and why not), whether a call has the GPU, and (with the program key) the save folder. | none |

- **Audio comes back as a file path**, in the app's save folder, so an agent can open or send it.
  A tool's answer has the text for the agent and the same facts as structured fields.
- **Each agent can have its own voice.** The **MCP agents** card on the **API** tab lists each
  agent seen since the app started, plus any added by name, with a voice to pick for each. When
  `speak` names no `voice` (and no `instruction`), it uses that agent's voice; with none set, or
  a voice since deleted, the app's own. An agent's name is the `agent` field, else the
  `X-Program` header, else the client name it gave when it connected (letters, digits, `-` and
  `_`; other characters become `_`).
- **Keys:** every tool works without a key except `save_voice` and `transcribe` (both read a file
  on this computer by its path), which need the program key in the `X-AVT-Key` header of the MCP
  connection (see [Keys for the local API](#keys-for-the-local-api)). Without it the tool answers
  that it needs a key, and `check_health` leaves out the save folder.
- **Errors:** a tool that fails answers its reason as text, marked as an error, so the agent can
  read it and try again (for example a file that cannot be read, a voice that does not exist, or
  "aiVoiceTools is on a call"). Protocol mistakes get JSON-RPC errors: -32700 not JSON, -32600 a
  batch or not JSON-RPC 2.0, -32601 an unknown method, -32602 an unknown tool.

**ElevenLabs-compatible API.** A program written for ElevenLabs' text-to-speech API can use the
app instead: set its base URL to `http://127.0.0.1:8765/elevenlabs`. The calls:

- `GET /elevenlabs/v1/voices` and `GET /elevenlabs/v1/voices/{voice_id}`: the voices. A voice's
  `voice_id` is its name (a preset, a saved voice or `designed:<name>`); in an address, encode
  spaces as `%20`.
- `POST /elevenlabs/v1/text-to-speech/{voice_id}`: speaks `text` and answers the whole audio.
- `POST /elevenlabs/v1/text-to-speech/{voice_id}/stream`: the same, sent while it is made with
  `pcm_24000` (a `wav_24000` answer comes whole).
- `GET /elevenlabs/v1/models`: one model, `aivoicetools` (whatever model the app has loaded).

The audio is `wav_24000` (a WAV file, the default) or `pcm_24000` (raw 16-bit mono samples at
24 kHz; this endpoint stays 16-bit, WAV included, since programs written for ElevenLabs expect it), chosen with `?output_format=`; other formats, such as MP3, are refused with 422.
`voice_settings.speed` sets the speed, `seed` and `language_code` work as in the app's own
speech call, and `model_id`, `stability`, `similarity_boost` and `style` are taken but not
used. No key is needed (an `xi-api-key` header is ignored). Errors come as
`{"detail": {"status": "...", "message": "..."}}`: 404 `voice_not_found`, 422 for a missing
`text` or another format, and the app's own reasons otherwise.

```
curl -s -X POST "http://127.0.0.1:8765/elevenlabs/v1/text-to-speech/Calm%20narrator" \
  -H 'Content-Type: application/json' -d '{"text": "Hello there."}' -o hello.wav
```

The [API Manual](aiVoiceTools-API-Manual.md) (section 15) has every tool and call with each field,
examples, limits and errors.

### Windows speech voices (SAPI)

On Windows, the app's voices can also be used by programs that read aloud with Windows speech
voices (SAPI 5): reading and document tools, ebook readers, and scripts that use the Windows
speech voices. Each voice appears in the program's voice list as **aiVoiceTools - <name>**: the
presets, your saved voices and designed voices (**aiVoiceTools - <name> (designed)**). One more,
plain **aiVoiceTools**, speaks with whatever voice the app is set to.

- **Turning it on:** on the **API** tab, with **Local API** on, turn on **Windows speech voices**
  and answer the administrator prompt. Turning it off (one more prompt) takes the voices out of
  the lists again. The installer carries them (the **Windows speech voices** option on its
  features page, on by default); a copy installed without that option shows the row grayed out.
- **How it works:** a small part of the app, loaded by Windows into the program that reads aloud,
  sends the text to the Local API on this computer (127.0.0.1) and passes the speech back as it is
  made. It has no voice model of its own, and nothing leaves the computer. Both 64-bit and 32-bit
  programs are covered.
- **When the app is closed:** the voices stay in the lists. The first speech starts the app and
  waits for its voice model to load (up to 2 minutes), so the first sentence after starting the
  computer takes a while. Keep **Local API** on: with it off the voices cannot speak.
- **Speed:** speech starts after the voice model's usual wait (a few seconds with a GPU), so it
  suits reading documents and books more than a screen reader that speaks every key press.
  Windows Narrator uses its own voice list and does not show these voices.
- **Long documents** are sent to the app a couple of thousand characters at a time, cut at the
  end of a sentence, so speech starts sooner and any length works.
- **Program settings:** the program's speed (rate) and volume are followed. Programs that light
  up the word being read get word positions estimated from the text, so the highlight can run a
  little ahead or behind.
- **Updates:** the app checks at launch, and when an update carries a new version of the voices
  it registers them again (one administrator prompt). If you cancel the prompt, the setting
  turns off.

### Keys for the local API

Since 0.3.12 the local API has two kinds of calls:

- **Calls for other apps, with no key:** speech (`POST /v1/audio/speech`, `POST /v1/audio/length`,
  `GET /v1/voices`), speech to text (`POST /v1/audio/transcriptions`, `/v1/audio/translations`,
  `GET /v1/stt/models`), listening to Record (`GET /v1/listen`, `POST /v1/listen/hangup`,
  `GET /v1/audio/live`, `GET /v1/audio/live/status`), the API's own description
  (`/openapi.json`, `/docs`), the MCP server (`/mcp`; its `save_voice` tool needs the program
  key) and the ElevenLabs-compatible calls (`/elevenlabs/v1/`).
- **The web page's own calls, with a key:** every path under `/v1/app/`, `/v1/page/` and
  `/v1/files/` (settings, models, saved voices, subtitles, the Call tab, Record on and off, saved
  files, the request list). Without the key they answer 401 "This call needs a key".

The app makes two new keys each time it starts:

- **The page key** is only in the link to the web page on the **API** tab, after a `#` (a part of
  an address the browser never sends to a server). Open the web page from that link; the page
  keeps the key for its browser tab, so reloading works. A page opened by typing the address says
  it needs a key. The page key can do everything the window can.
- **The program key** is written to `api-key.txt` in the app's data folder while the Local API is
  on, readable by your user only, and removed when the API turns off. It is in
  `~/Library/Application Support/aiVoiceTools/api-key.txt` on a Mac,
  `%APPDATA%\aiVoiceTools\data\api-key.txt` on Windows and
  `~/.local/share/aivoicetools/api-key.txt` on Linux (all lowercase there, or under
  `$XDG_DATA_HOME/aivoicetools` when that is set). A second copy started with `AIVOICETOOLS_HOME`
  keeps it in `data/api-key.txt` inside that folder. Another app sends it as the `X-AVT-Key`
  header; a file download may send it as `?key=` instead.

The program key does everything the web page's calls do, except three things that only the window
and its web page can do (403 with the program key):

- press a **Call** tab button (Host, Join, Call Remote, Record, mute, rename, sound),
- change a call setting (any setting named `call_...`: the call's name, microphone, speakers,
  seats, own port, recording and mixing),
- turn **Record** on (turning it off works).

With the program key, the call's address in `GET /v1/app/state` is empty (`null`), since it holds
the call's token. So no other app can put your microphone on a call, host one, record it, hand
out its token or start listening to your microphone.

For example, reading the app's state from a script:

```
KEY=$(cat ~/.local/share/aivoicetools/api-key.txt)
curl -s -H "X-AVT-Key: $KEY" http://127.0.0.1:8765/v1/app/state
```

The answer's `call.app_devices_installed` says whether aiVoiceTools Devices (the devices of App
Input and Browser Input) is installed. On Linux it says whether PipeWire is there for the app to
make them.

The key changes each time the app starts, so read the file again after a restart.

On a computer with no screen (the app running headless), there is no API tab to click. Open the
web page with the program key instead, `http://127.0.0.1:8765/#key=<the contents of api-key.txt>`:
it works, except the Call tab's buttons and turning Record on.

### MOSS-TTS-Local 1.5 and the move from MOSS-TTS 1.5

MOSS-TTS-Local 1.5 is the MOSS model in the app since 0.4.0, when it replaced MOSS-TTS 1.5. It
has every feature MOSS-TTS 1.5 had. It speaks at 48 kHz (mono, like
everything in the app), so played and saved speech is 48 kHz while it runs.

- **Sizes.** It comes in three sizes, picked by video memory unless you pick one by hand:
  **Standard (8-bit)** on a GPU with 11 GB or more (so a 12 GB card clones on the GPU too),
  **Small (4-bit)** below that, and **Full precision (16-bit)** only by hand. It needs about
  7.9 GB free for Standard, 6.3 GB for Small and 11.2 GB for Full precision, and loads a smaller
  size downloaded when the chosen one does not fit.
- **Downloads.** Its files go to the models folder's `moss-local` folder. The 8-bit backbone
  (4.6 GB) and the codec file (4.5 GB, shared by every size) are downloaded as published. Small is
  made on this computer from the 8-bit file. Full precision is made from the published
  full-precision weights (a 9.1 GB download, deleted once the file is made).
- **Voices.** Designed voices, clones, saved voices and voice runs all work. A voice saved with
  it speaks on Breeze-TTS-2 as a clone of the clip kept beside it, and the reverse. Kept clips
  stay at 24 kHz.
- **Cloning** encodes the clip on the GPU when it has room for that step, otherwise on the CPU,
  which takes longer before the first sound.
- **The local API.** `"family": "moss-local"` in `POST /v1/app/settings` switches to it (`"moss"`
  switches to it too); while it runs, `/v1/app/moss` downloads, picks and deletes its sizes. The
  picked size downloads by itself, except in a [separate copy](#running-a-second-copy), where
  Download (or `/v1/app/moss`) fetches it. WAV answers are 48 kHz; raw PCM answers and the
  ElevenLabs-compatible calls stay at 24 kHz.

What happened to MOSS-TTS 1.5 when you updated:

- **Settings.** If MOSS-TTS 1.5 was your engine, the app now speaks with MOSS-TTS-Local and picks
  its size by itself, then downloads it as on a new install.
- **Saved voices.** A voice saved with MOSS-TTS 1.5 is saved again with MOSS-TTS-Local the first
  time it plays, from the short clip the app kept beside it. This takes a few seconds, once. The
  old file stays beside it as `<name>.breeze.moss15`, and its clip stays as it was. A voice with
  no clip kept beside it (saved before 0.2.72 and never played on its own family since) cannot
  be moved this way: it speaks from its seed, which is another voice. Import its `.aivoice`
  export instead, if you have one.
- **Exported voices.** Every `.aivoice` file holds clips of the voice reading the short and long
  scripts, so a voice exported from MOSS-TTS 1.5 imports on MOSS-TTS-Local (or Breeze-TTS-2) and
  is cloned from its clip.
- **Model files.** The app no longer downloads or uses MOSS-TTS 1.5's files, and it does not
  delete them. They stay in the models folder's `moss` folder until you delete that folder
  yourself, which gives back up to about 35 GB.

### Model speed on a Mac

How fast each model speaks on an **M1 Max Mac Studio**, on the GPU (Metal), measured with 0.4.28
on 2026-12-02. Take it as a baseline: the M1 Max is the oldest Mac Studio chip, so any newer Mac
Studio (M1 Ultra, M2, M3 or M4 Max and Ultra) should be faster. Each model read the same 48-word text in the preset voice "Calm
narrator" with seed 1, three times in a fresh launch: the first run warms up, and the speed is the
average of runs 2 and 3.

| Model | Files on disk | Speed (x real time) | Warm-up run | Audio made | Peak memory | Launch to ready |
|---|---|---|---|---|---|---|
| MOSS-TTS-Local 4-bit (Q4_K_M) | 6.9 GB | 1.96x | 1.87x | 23.4 s | 5.6 GB | 2.1 s |
| MOSS-TTS-Local 8-bit (Q8_0) | 9.1 GB | 1.89x | 2.15x | 16.6 s | 7.2 GB | 2.1 s |
| MOSS-TTS-Local 16-bit (BF16) | 12.5 GB | 1.55x | 1.40x | 15.0 s | 10.0 GB | 3.1 s |
| Breeze MLX 16-bit (HQ8 off) | 7.6 GB | 1.23x | 1.00x | 15.3 s | 9.2 GB | 7.2 s |
| Breeze MLX HQ8-bit (Breeze's default) | 7.6 GB | 1.71x | 1.69x | 13.7 s | 8.3 GB | 2.1 s |
| Breeze GGUF F16 (HQ8 off) | 6.3 GB | 1.02x | 0.82x | 17.0 s | 8.3 GB | 3.2 s |
| Breeze GGUF F16 with HQ8 on | 6.3 GB | 1.11x | 1.11x | 17.3 s | 9.1 GB | 3.1 s |
| Breeze GGUF 8-bit (Q8_0) | 3.6 GB | 1.00x | 0.85x | 13.4 s | 5.3 GB | 2.1 s |
| Breeze GGUF 4-bit (Q4_K) | 2.5 GB | 1.21x | 1.04x | 16.3 s | 4.4 GB | 1.6 s |

- **Speed** is seconds of audio made per second of waiting, times real time: 2.0x makes speech
  twice as fast as it plays. Higher is faster.
- **Peak memory** is the app's whole memory footprint (on Apple silicon it includes GPU memory).
- **Launch to ready** is from starting the app until the model is loaded, with the files already
  in the disk cache; the first load after the Mac restarts takes longer.
- MOSS file sizes include the 4.5 GB extras file that every MOSS size needs.
- The same seed reads a little differently at each size, so the audio lengths differ.
- MOSS 4-bit and 8-bit are about level and faster than any Breeze model; MOSS 8-bit varies from
  run to run (1.89x to 2.2x). On MLX, HQ8 is faster than 16-bit and uses about 0.9 GB less
  memory; on GGUF F16 it helps little and uses more.

### MOSS-TTS-Local speed on each GPU

MOSS-TTS-Local 8-bit on three computers, measured on 2026-12-07 with the build after 0.5.13 (the
Radeon memory fix and the sound decoded while the next frames are made). Speed is seconds of
audio made per second of waiting.

| Computer and GPU | Backend | Speed (x real time) | Measured with |
|---|---|---|---|
| AMD Radeon RX 9070 XT (16 GB), Windows | Vulkan | 4.3x (4.5x on a short text) | an audiobook in the app; the timing example |
| NVIDIA GeForce RTX 4080 Laptop GPU (12 GB), Windows | CUDA | 4.25x | the timing example, a 30 s text, seed 1 (2026-12-08) |
| NVIDIA GeForce RTX 4080 Laptop GPU (12 GB), Windows | Vulkan | 3.7x | the timing example, a 30 s text, seed 1 (2026-12-08) |
| Apple M1 Max Mac Studio | Metal | 2.1x | an audiobook in the app |

- Before these fixes the Radeon RX 9070 XT ran MOSS-TTS-Local at 0.5x to 0.8x: AMD's Windows
  driver had put part of the model in system memory, which the card reads over PCIe. On AMD's own
  driver the app now keeps it in the card's memory.
- Two speeches at once do not add up: on the laptop two 4-bit jobs together ran only 4% more
  than one alone, because the GPU is already busy reading the model. A GPU monitor that shows
  about 45% on Vulkan is under-counting that kind of work.
- Settings > About shows **Last Measured TTS Speed**, the speed of your own last finished speech.
- CUDA builds ran at about 1.8x on that laptop until 2026-12-08, when CUDA graphs were turned on
  (each pass goes to the GPU as one launch instead of one a step).
- The NVIDIA laptop is limited mostly by its memory speed (the model's weights are read once for
  each frame of sound), so a desktop card with faster memory runs faster.

### GPU details and the log

- **Threads:** the engine never uses the efficiency cores: the number of threads is capped at the
  performance cores, and its threads ask macOS for user-initiated priority, which keeps them on
  those cores (macOS places threads itself; an app can steer them but not pin them).
- **Built-in GPUs:** a GPU built into the processor is passed over for the CPU, which is usually
  faster than it, except NVIDIA GB10 (DGX Spark) and AMD Ryzen AI Max (Radeon 8040S, 8050S,
  8060S).
- **Choosing the device for one copy:** the `AIVOICETOOLS_DEVICE` variable (`cpu` or `gpu`) sets
  the device for one copy of the app.
- **The GPU check:** on Windows and Linux the app first checks, in a separate copy of itself, that
  the GPU can run the model, so a GPU driver that crashes cannot take the app with it: the app
  then runs on the CPU and says why. With Auto the result is remembered until the next version or
  model; a GPU chosen by name is checked on every start.
- **The engine line:** it says where the engine runs, by the GPU's own name ("Apple GPU" on a
  Mac, for example "MOSS-TTS-Local 1.5 · AMD Radeon RX 9070 XT"), followed while it runs on a GPU by
  "GPU Free:" and the GPU's free memory (on a Mac, Metal's working set for the app less what the
  app's GPU buffers hold, so a bigger model shows less free), or "Breeze-TTS-2 · CPU only (no
  usable GPU found)". Only the open tab's model stays on the GPU: Speak and Voices keep the voice
  model, Transcribe keeps speech to text.
- **On the CPU:** the first job on the CPU measures how fast it is, and a one-time note says so
  (on the CPU speech takes a few times its own length).
- **The log:** `aivoicetools.log` in the app's data folder (on Windows
  `%APPDATA%\aiVoiceTools\data`). With Settings > **Debug log** off it gets only errors,
  warnings (a failed GPU check and why the app uses the CPU, a window frame that held the window
  up for more than 2 seconds, with what was going on) and crashes. With it on, it also gets the
  GPU check's own lines and time, how long the window took to first draw, and everything else
  the app does (see [Settings](#settings)). Each line starts with the local date and time.

### Running a second copy

A second, separate copy (for trying a new version beside the everyday one) starts with the
`AIVOICETOOLS_HOME` variable naming a folder: its settings, voices, recent audio, log and saved
speech go there, its title says "(separate copy)", and it runs alongside the everyday copy. It
uses the standard models folder (or the one `AIVOICETOOLS_MODELS` names), so nothing is
downloaded twice; it never starts a download by itself, and deleting a model in either copy
deletes it for both. Turn on the local API in only one copy, or give the separate copy another
port in Settings, since both use 8765 otherwise. For example, in PowerShell:
`$env:AIVOICETOOLS_HOME = "C:\claude\test-home"; .\aivoicetools.exe` (the variable stays set
for that PowerShell window); on a Mac:
`AIVOICETOOLS_HOME=~/test-home /Applications/aiVoiceTools.app/Contents/MacOS/aivoicetools`.

### LiveStream to an Icecast server

LiveStream sends the call to an Icecast server you run or rent; the app never runs a server
itself. It connects the way Icecast 2.4 and later expect a source: an HTTP `PUT` to the mount
point with your username and password (Basic login), `Content-Type: audio/mpeg` and these
stream details:

- `ice-name`: the app's name and "LiveStream"
- `ice-public: 0`, so the server does not list the stream in public directories
- `ice-audio-info`: 1 channel, 48000 Hz, 128 kbit/s

If the server does not take `PUT` (an older Icecast), the app tries the older `SOURCE` request
once. Only plain connections are made (no `https`), so use the server's plain source port,
usually 8000. On the server, the source password is `<source-password>` in `icecast.xml`, or a
`<mount>` of its own with `<username>` and `<password>` for one mount point only.

What goes out is the same mix you hear plus your own voice as the others hear it, so it is
mono 48 kHz like the call, encoded as MP3 by the app's own encoder at 128 kbit/s. When the app
has nothing new to send for a moment (a headphone card was lost), it sends silence, so the
server keeps the stream open.

The password is kept in `livestream-password.txt` in the app's data folder, readable by your
user only; it is never in the settings file and never written to the log. Emptying the
Password box deletes the file. Each connect, drop and retry is written to `aivoicetools.log`
(in lines starting with `call:`): problems always, the rest with Settings > **Debug log** on.

### M4B on Linux needs ffmpeg

On Linux, aiVoiceTools uses your installed ffmpeg to encode the AAC audio of M4B audiobooks.
This is for licensing reasons, not technical ones: AAC is a patent-licensed format. macOS and
Windows include a licensed AAC encoder, and aiVoiceTools uses that on those systems. Linux
doesn't include one we can ship, so the app runs the ffmpeg you install as a separate program
(it is never built into or shipped with the app, and the app never installs it). ffmpeg is not
used on Mac or Windows. MP3 and WAV output never need ffmpeg.

If ffmpeg is missing, M4B shows the command for your system with a **Copy** button; run it in a
terminal, then press **Check again**.

Ubuntu, Debian, Linux Mint, Pop!_OS:

```
sudo apt install ffmpeg
```

Fedora (its own `ffmpeg-free` has no AAC encoder; this installs the full ffmpeg from RPM
Fusion):

```
sudo dnf install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm && sudo dnf swap ffmpeg-free ffmpeg --allowerasing
```

Arch, Manjaro:

```
sudo pacman -S ffmpeg
```

openSUSE (the Packman repository may be needed for AAC):

```
sudo zypper install ffmpeg
```

Other systems: install ffmpeg with your package manager, or see
https://ffmpeg.org/download.html. The app checks that `ffmpeg -encoders` lists `aac`.

### Cohere Transcribe 2 models

Cohere Transcribe 2.0 (2B) and Cohere Transcribe 2.0 Nano are speech-to-text models by Cohere
and Cohere Labs, released under the Apache License 2.0 and trained from scratch by Cohere. The
app downloads Cohere's own published files from Hugging Face (`CohereLabs/cohere-transcribe-2.0`
and `CohereLabs/cohere-transcribe-2.0-nano`: `model.safetensors`, `config.json`,
`tokenizer.json` and `alignment_tokenizer/tokenizer.json`) and reads them with our own engine,
written for aiVoiceTools in Rust on ggml, like the Whisper engine. On the same audio it writes the
same text and word times as Cohere's reference code.

- **Languages:** ar, de, el, en, es, fr, it, ja, ko, nl, pl, pt, vi and zh. With **Detect**, Cohere
  writes the language it hears but does not say which it is, so the transcript's language is
  left empty (Japanese, Chinese, Korean, Arabic and Greek are told from their script). Pick the language for short
  clips (under about 4 seconds).
- **Other languages and Translate:** a Cohere model hands bg, cs, da, et, fi, hr, hu, lt, lv,
  mt, ro, ru, sk, sl, sv and uk to Parakeet 0.6B v3 (Fast Non-English) when it is downloaded
  (Whisper when it is not), and every other language and translations to Whisper Large v3
  (Translate to English) when it is downloaded. Without the model it needs, it says which to
  download.
- **Long audio** is cut into pieces of up to 35 seconds at the quietest tenth of a second in the
  last 5 seconds before each cut, as Cohere's own code does; audio up to 30 seconds is one piece.
- **Word timings** come from Cohere's word-timing head, in steps of 80 ms.
- **Memory:** loaded as 8-bit, Cohere 2B takes about 2.4 GB and Nano about 0.5 GB.

### Parakeet model

Parakeet TDT 0.6B v3 is a speech-to-text model by NVIDIA, released under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The app downloads NVIDIA's own
published files from Hugging Face (`nvidia/parakeet-tdt-0.6b-v3`: `model.safetensors`,
`config.json` and `tokenizer.json`), converts them to 8-bit as they load, and reads them with our
own engine, written for aiVoiceTools in Rust on ggml from NVIDIA's published model description.
It is never the default and never downloads by itself: pick **Parakeet 0.6B v3 (Fast Non-English)**
in **Speech model** and download it. Once downloaded, it also makes the transcripts a Cohere model
cannot in the 16 languages Parakeet adds, so Cohere 2B can stay the **Speech model**.

- **Languages:** bg, cs, da, de, el, en, es, et, fi, fr, hr, hu, it, lt, lv, mt, nl, pl, pt, ro,
  ru, sk, sl, sv and uk. It finds the language by itself; the transcript's language is the one you
  picked, or left empty with **Detect**.
- **Other languages and Translate:** handed to Whisper Large v3 (Translate to English) when it is
  downloaded, as with Cohere.
- **Long audio** is cut into pieces of up to 20 seconds at the quietest tenth of a second in the
  last 10 seconds before each cut; audio up to 10 seconds is one piece. Short pieces are more
  accurate: on Google's FLEURS test, 20-second pieces cut Romanian errors from 28% to 15% and
  Czech from 19% to 11% compared with 120-second pieces.
- **Word timings** come from the frame each word piece is read at, in steps of 80 ms.
- **Memory:** loaded as 8-bit, about 0.7 GB.

## Future features

Planned for later, not in the app yet.

- **IPv6 calls:** Host would listen on IPv6 as well as IPv4 and show both addresses, so a guest
  can paste either. With IPv6 there is no address sharing (NAT), so more computers could host,
  but most home routers and phone carriers block incoming IPv6 until it is allowed. IPv4 stays
  the fallback. Calls are IPv4 only for now.

## Model licenses

aiVoiceTools does not include any model. Each one is a separate download from its publisher, made
only when you choose it (the voice model the app starts with only after you accept its license),
and each comes under its own license, not the app's. Its terms are between you and the model's
publisher; a model you never download never applies to you.

| Model | Used for | License | Commercial use |
| --- | --- | --- | --- |
| Breeze-TTS-2 (BreezeBlue), with the HoppouAI GGUF and MLX copies | Speech | BreezeBlue Research and Non-Commercial | No, without a separate license |
| MOSS-TTS-Local 1.5 and MOSS-Audio-Tokenizer-v2 (OpenMOSS) | Speech | Apache 2.0 | Yes |
| Supertonic 3 (Supertone) | Speech, CPU Only | BigScience OpenRAIL-M | Yes, with use rules |
| Whisper large-v3 (OpenAI) | Speech to text | MIT | Yes |
| Cohere Transcribe 2.0 and Nano (Cohere) | Speech to text | Apache 2.0 | Yes |
| Parakeet TDT 0.6B v3 (NVIDIA) | Speech to text | CC BY 4.0 | Yes, with credit |
| SAVA (Inworld AI) | Smart ends | Apache 2.0 | Yes |
| Voice Isolator (Inworld AI) | Clean voice | Apache 2.0 | Yes |

- **Breeze-TTS-2:** licensed under the
  [BreezeBlue Research and Non-Commercial License Agreement](https://huggingface.co/BreezeBlue/Breeze-TTS-2/blob/main/LICENSE).
  Copyright (c) 2026 RESONIA, INC. All Rights Reserved. The weights are for research and
  non-commercial use only; commercial use needs a separate written commercial license from
  BreezeBlue (RESONIA, INC., doing business as BreezeBlue). The HoppouAI GGUF files and the MLX
  copies are converted from these weights and come under the same license. The app shows the
  license for you to accept before the first download. Its audio tokenizer is based on Qwen3-TTS
  by the Alibaba Qwen Team (Apache License 2.0).
- **MOSS-TTS-Local 1.5:** the weights and codec by the OpenMOSS team, under the
  [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Every size is made on your
  computer from the weights OpenMOSS publishes.
- **Supertonic 3:** Supertone's own weights, under the
  [BigScience OpenRAIL-M license](https://huggingface.co/Supertone/supertonic-3/blob/main/LICENSE),
  which allows commercial use within its use rules. Anything you publish that was made with it
  must clearly say it is machine generated, and you may not use it to imitate a real person
  without their consent. The license also rules out, among others, unlawful use, harming minors,
  harassment, harmful false information, discrimination and medical advice. If you pass the model
  on, those rules go with it. The app never includes or downloads Supertonic 3 before you accept
  this license, also on a computer with no GPU, where it is the starting engine: declining
  downloads nothing, and **Use Breeze-TTS-2 instead** switches to Breeze-TTS-2 (whose own license
  then applies).
- **Whisper large-v3:** OpenAI's weights, under the MIT license.
- **Cohere Transcribe 2.0 and Nano:** Cohere's weights, under the Apache License 2.0.
- **Parakeet TDT 0.6B v3:** NVIDIA's weights, licensed under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The app converts them to 8-bit as they
  load; that is the only change. NVIDIA does not endorse aiVoiceTools.
- **SAVA and Voice Isolator:** Inworld AI's weights and code, under the
  [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

## License

aiVoiceTools is licensed under MIT + Commons Clause (see `LICENSE`), with Take Two Partners, LLC
as licensor and copyright holder. This applies from version 0.4.26; earlier releases keep the
license they were published with. The models come under their own licenses; see
[Model licenses](#model-licenses).

## Credits

- **Voice model:** [Breeze-TTS-2](https://huggingface.co/BreezeBlue/Breeze-TTS-2) by BreezeBlue
  (RESONIA, INC.), research and non-commercial license (see [Model licenses](#model-licenses)).
  The weights are not part of the app: you download them after accepting the license. Its audio
  tokenizer is based on Qwen3-TTS by the Alibaba Qwen Team (Apache License 2.0).
- **Voice model:** [MOSS-TTS-Local 1.5](https://huggingface.co/OpenMOSS-Team/MOSS-TTS-Local-Transformer-v1.5)
  and its codec [MOSS-Audio-Tokenizer-v2](https://huggingface.co/OpenMOSS-Team/MOSS-Audio-Tokenizer-v2),
  by the OpenMOSS team ([Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)). Every
  size is made on your computer from the weights OpenMOSS publishes. The weights are not part of
  the app: you download them when you choose it. Its engine is our own, written
  for aiVoiceTools in Rust on ggml after the published design.
- **Voice model (CPU Only):** [Supertonic 3](https://huggingface.co/Supertone/supertonic-3) by
  Supertone, OpenRAIL-M license (see [Model licenses](#model-licenses)). The weights are not part
  of the app: you download them after accepting the license. The engine is our own, written for
  aiVoiceTools in Rust from the published model files, with no ONNX runtime.
- **Inference engine:** [Breeze-TTS-2.cpp](https://github.com/HoppouAI/Breeze-TTS-2.cpp) by
  HoppouAI (Apache License 2.0), included with aiVoiceTools changes (see
  [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)); the GGUF weights come from
  [HoppouAI/Breeze-TTS-2.cpp](https://huggingface.co/HoppouAI/Breeze-TTS-2.cpp) on Hugging Face.
- **Speech to text:** our own engine, written for aiVoiceTools in Rust on ggml after the
  published Whisper design (Radford et al., "Robust Speech Recognition via Large-Scale Weak
  Supervision", 2022). The weights are OpenAI's Whisper large-v3 model (MIT), downloaded from
  [Hugging Face](https://huggingface.co/openai).
- **Speech to text (Cohere):** Cohere Transcribe 2 by Cohere, Apache 2.0
  ([2B](https://huggingface.co/CohereLabs/cohere-transcribe-2.0),
  [Nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano); notice in
  [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)). The weights are downloaded from
  Hugging Face when you choose them. The engine is our own, written for aiVoiceTools in Rust on
  ggml from Cohere's published model description.
- **Speech to text (Parakeet):** [Parakeet TDT 0.6B v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3)
  by NVIDIA, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The weights
  are downloaded from Hugging Face when you choose them and converted to 8-bit as they load. The
  engine is our own, written for aiVoiceTools in Rust on ggml from NVIDIA's published model
  description. NVIDIA does not endorse aiVoiceTools.
- **Speech detection (Smart ends):** the [SAVA](https://github.com/inworld-ai/sava) speech and
  end-of-turn model by Inworld AI ([Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0),
  weights and code; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)). The weights are
  downloaded from [Hugging Face](https://huggingface.co/inworld/sava) when first needed. The
  engine is our own, written for aiVoiceTools in Rust from the published model card.
- **Voice isolation (Clean voice):** the
  [Voice Isolator](https://github.com/inworld-ai/voice-isolator) models by Inworld AI
  ([Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0), weights and code; see
  [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)). The weights are downloaded from
  Hugging Face when first needed. The engine is our own, written for aiVoiceTools in Rust on
  ggml, and its output matches the reference implementation's.
- **Tensor library:** [ggml](https://github.com/ggml-org/ggml) (MIT).
- **Windows speech voices:** our own code, written for aiVoiceTools in Rust from Microsoft's
  published SAPI 5 documentation. The idea of listing voices from a live list through SAPI's
  voice list entry came from studying
  [NaturalVoiceSAPIAdapter](https://github.com/gexgd0419/NaturalVoiceSAPIAdapter) by gexgd0419
  (MIT); none of its code is used.
- **MP3 encoder (MP3 Also):** our own, written for aiVoiceTools in Rust from the published MPEG-1
  Audio standard (ISO/IEC 11172-3, Layer III), using the standard's own Huffman code and
  filter bank tables.
- **MLX engine:** written for aiVoiceTools in Rust on [MLX](https://github.com/ml-explore/mlx) by
  Apple (MIT) through [mlx-rs](https://github.com/oxideai/mlx-rs) (MIT or Apache License 2.0);
  converted weights are the copies on Hugging Face tagged `breeze_tts` and `mlx`.
