# Session Craft — Free Audio Stem Splitter, 6-Stem Mixer & Offline Music Practice App

<div align="center">

<h3>Separate any local song into 6 stems offline — mute vocals, isolate drums or bass, loop tricky bars, and mix separated stems in your DAW with SessionCraft.vst3.</h3>

![Community Edition — Free Offline](https://img.shields.io/badge/Community_Edition-Free%20%E2%80%A2%20No%20Cloud-10b981?style=for-the-badge)
![6-Stem AI Separation — Local HTDemucs](https://img.shields.io/badge/Stems-6--Stem%20Local%20AI-8b5cf6?style=for-the-badge)
![Bundled DAW Plugin — SessionCraft.vst3](https://img.shields.io/badge/Plugin-SessionCraft.vst3%20Bundled-2563eb?style=for-the-badge)
![MP3 + WAV + FLAC — .scraft Projects](https://img.shields.io/badge/Audio-MP3%20%2B%20WAV%20%2B%20FLAC-d97706?style=for-the-badge)
![A/B Loops + Speed + Pitch + Chords](https://img.shields.io/badge/Practice-A%2FB%20Loops%20%2B%20Chords-0f766e?style=for-the-badge)
![Native Rust Engine — Dark / Light UI](https://img.shields.io/badge/Engine-Native%20Rust%20%E2%80%A2%20Offline-475569?style=for-the-badge)

[![Community Edition: Free](https://img.shields.io/badge/Community_Edition-Free-16a34a?style=for-the-badge)](https://hannes-software.com/session-craft/download/) [![Linux](https://img.shields.io/badge/Linux-Desktop-f59e0b?style=flat-square&logo=linux)](https://hannes-software.com/session-craft/download/) [![Windows](https://img.shields.io/badge/Windows-Desktop-2563eb?style=flat-square&logo=windows)](https://hannes-software.com/session-craft/download/) [![macOS](https://img.shields.io/badge/macOS-Desktop-64748b?style=flat-square&logo=apple)](https://hannes-software.com/session-craft/download/)

**[Download Community Edition](https://hannes-software.com/session-craft/download/)** · [Watch demo](https://hannes-software.com/watch/session-craft/) · **[Listen to 6 Stem Samples](https://hannes-software.com/session-craft/#media-samples)** · **[Try Browser Speed & Pitch](https://hannes-software.com/tools/audio-speed-pitch-changer/)**

[Why Session Craft](#why-session-craft) · [Comparison](#how-session-craft-compares) · [Signal Flow](#local-6-stem-pipeline--daw-routing) · [6-Stem Playbook](#6-stem-rehearsal--minus-one-playbook) · [DAW VST3 Setup](#mixing-stems-in-your-daw-with-sessioncraftvst3) · [Editions](#community-edition-vs-optional-licensed-workflows) · [Downloads](#downloads) · [FAQ](#frequently-asked-questions)

![Session Craft offline 6-stem separation and A/B loop practice workbench showing individual faders for vocals, drums, bass, guitar, keyboard, and other.](https://images.hannes-software.com/assets/session-craft/screenshots/workbench-overview-eca11c8547.webp)

<sub><strong>Session Craft v0.2.4</strong> dark studio workbench on <code>Afterglow.wav</code> (<code>A min · 102 BPM</code>) — OLED harmonic cockpit, synchronized waveform and chord lane, A/B loop markers, and 6-stem faders (<strong>Vocals · Drums · Bass · Guitar · Keyboard · Other</strong>).</sub>

</div>

---

> [!TIP]
> **Hear the separation in 5 seconds before you install:** Open the **[6 stem listening samples](https://hannes-software.com/session-craft/#media-samples)** and toggle **Full mix → Drums → No drums → Bass → Guitars → No guitars** mid-bar without stopping playback. Then download the free Community Edition, drop in a local `MP3`, `WAV`, or `FLAC` file, let v0.2.4 detect tempo and separate all six stems on your own machine, mute your instrument, and drop **A** and **B** loop points around the chorus.

---

## Why Session Craft?

Most musicians searching for an **audio stem splitter**, **free music stem splitter**, or dedicated **music practice app** run into the same three walls: cloud vocal removers that queue uploads, cap monthly track minutes, and lock desktop workflows behind recurring subscriptions; batch-only model runners with no real-time loop mixer or DAW bridge; or classic slow-downers that stretch the full stereo mix without letting you mute the original singer, drummer, or bassist.

**Session Craft** brings the entire rehearsal loop into one fast, local desktop workbench:

- **Full-song 6-stem separation 100% offline:** Drop in any local `MP3`, `WAV`, or `FLAC` song you have permission to use and split it into **Vocals, Drums, Bass, Guitar, Keyboard, and Other** locally using bundled HTDemucs neural separation — zero cloud uploads, zero track-length caps, and zero account required for Community Edition.
- **Loudness-consistent rehearsal mixing (v0.2.4):** Version `0.2.4` starts tempo detection automatically as soon as you drop a song in and preserves consistent playback loudness before and after separation, so your ears evaluate true stem clarity rather than being fooled by a post-split volume drop.
- **Precision A/B phrase looping & persistent `.scraft` sessions:** Mark an entrance one bar early with **A** and close the phrase with **B**, dial in a quiet guide vocal or drumless mix, and save a `.scraft` project for free so tomorrow’s rehearsal opens at the exact same bar and balance.
- **Bundled `SessionCraft.vst3` DAW companion:** The direct desktop installer includes `SessionCraft.vst3` for Windows, macOS, and Linux DAWs so you can lock separated stems to your host transport and automate stem levels inside a session.
- **Optional Pro tools when you need them:** Upgrade only if you want **independent speed and pitch control** (slow down tricky passages without shifting pitch or transpose a song to match a singer’s key), combined **chord & key detection** directly from audio, and custom **WAV / MP3 backing-track export**.

---

## How Session Craft Compares

Choosing between a cloud stem service, a batch-only model runner, a traditional slow-downer, and an integrated offline practice app depends on whether you rehearse live against songs, run offline batches, or need DAW sync. Here is how **Session Craft** compares:

| Tool | 100% Local Offline | 6-Stem Split | Live Solo/Mute + A/B Loop | Speed / Pitch + Chords | Bundled VST3 | Linux Native | Account Required |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Session Craft** | ✅ Local AI | ✅ Free Full Song | ✅ Free + `.scraft` | ✅ Optional Pro | ✅ Free VST3 | ✅ AppImage | ✅ None (Community) |
| **Moises.ai** | ❌ Cloud Upload | ⚠️ Tiered / Caps | ✅ App / Web | ✅ Subscription | ❌ No | ❌ No | ❌ Required |
| **LALAL.AI** | ❌ Cloud Upload | ⚠️ Minute Packs | ❌ Batch Preview | ❌ No | ❌ No | ❌ Web Only | ❌ Required |
| **Ultimate Vocal Remover (UVR)** | ✅ Local Models | ⚠️ Manual Models | ❌ Batch Export | ❌ No | ❌ No | ⚠️ Python Build | ✅ None |
| **Amazing Slow Downer** | ✅ Local | ❌ Full Mix Only | ✅ Loops | ✅ Speed / Pitch | ❌ No | ❌ No | ✅ License |
| **Transcribe!** | ✅ Local | ❌ EQ Filters | ✅ Loops | ✅ Speed / Notes | ❌ No | ✅ Yes | ✅ License |

**[Read our complete offline stem splitter & slow-downer comparison guide →](https://hannes-software.com/session-craft/help/compare-offline-stem-splitters-and-slowdowners/)**

> [!NOTE]
> **Honest scope boundary:** Session Craft is built for **rehearsing, dissecting, and practicing existing local recordings** — not for multitrack DAW recording, songwriting generation, or guaranteed artifact-free separation on every master. Dense commercial mixes where sub-bass, kick drum, and low synth occupy identical frequencies can still exhibit minor cross-stem bleed. Always test both **Solo** and **Mute** on a busy chorus before committing to a backing mix. Need written bass tablature from a recording? Use **[LowEnd Forge](https://hannes-software.com/lowend-forge/)**. Need five-line drum notation? Use **[Backbeat Forge](https://hannes-software.com/backbeat-forge/)**.

---

## Local 6-Stem Pipeline & DAW Routing

Every audio decode, neural separation pass, real-time mixer balance, and harmonic analysis runs strictly on your workstation — nothing leaves your disk:

```text
  Local MP3 / WAV / FLAC
            │
            ▼
  Auto Tempo Detect (v0.2.4)
  + Local 6-Stem HTDemucs
            │
   ┌────────┴────────┐
   ▼                 ▼
 Vocals / Drums    Guitar / Keys
 Bass              Other
   └────────┬────────┘
            ▼
   6-Fader Solo/Mute Mixer
   + A/B Phrase Looper
   + .scraft Save (Free)
            │
   ┌────────┼────────┐
   ▼        ▼        ▼
Speed &  Chords   SessionCraft
Pitch    & Key    .vst3 (DAW)
(Pro)    (Pro)    + Bus Forge
            │
            ▼
   Custom WAV / MP3 Export
```

---

## 6-Stem Rehearsal & Minus-One Playbook

### Anatomy of the Six Separated Stems

When local separation finishes, Session Craft maps the full recording across six phase-aligned faders with loudness matched to the original mix:

| Stem Track | Primary Content | What to Listen For During Setup |
| --- | --- | --- |
| **Vocals** | Lead vocal line plus close backing harmonies | Check chorus entrances; if harmonies vanish on full mute, leave Vocals low (`-14` to `-18 dB`) as a subtle guide |
| **Drums** | Kick, snare, hi-hat, cymbals, and main kit transients | Listen for kick punch when muting Bass; keep Drums forward when drilling pocket and timing |
| **Bass** | Electric bass, upright bass, or main low-end bass synth | Solo Bass against dense choruses to catch kick bleed and hear exact root-note phrasing under chord changes |
| **Guitar** | Rhythm strums, clean arpeggios, riffs, and lead solos | Mute Guitar for play-along rhythm practice, or solo it to pick out chord voicings and articulation |
| **Keyboard** | Acoustic piano, electric piano, organ, and lead keys | Solo Keyboard to hear voice leading; pair with Vocals when rehearsing piano-vocal arrangements |
| **Other** | Synth pads, brass, strings, auxiliary percussion, room wash | Solo **Other** before lowering it — sustained bass synths or horn cues often land here on dense tracks |

### Six Ready-to-Use Rehearsal Mixer Recipes

| Practice Goal | Mute / Lower | Boost / Keep Up for Cues | Practical Tip |
| --- | --- | --- | --- |
| **Karaoke & Vocal Phrasing** | Lower **Vocals** to quiet guide first, then Mute | Keep **Keyboard**, **Guitar**, and **Drums** clear | Keep the instrument that plays the pre-chorus pickup audible so you nail beat 1 |
| **Drumless Play-Along** | Mute **Drums** | Push **Bass** slightly forward (`+1` to `+2 dB`) | Lock your kick and snare directly onto the original bassist’s subdivisions |
| **Bass Line Study & Play-Along** | Mute **Bass** for play-along (or Solo **Bass** to transcribe) | Keep **Drums** up — especially the kick drum | If muting Bass thins the kick slightly on a dense mix, nudge **Bass** up just a touch instead of hard-muting |
| **Guitar Rhythm / Lead Rehearsal** | Mute **Guitar** | Keep **Bass** and **Drums** tight and balanced | Solo **Guitar** on fast passages, then flip back to muted Guitar on the next loop pass |
| **Keyboard / Piano Comping** | Mute **Keyboard** | Keep **Vocals** and rhythm section balanced | Check **Other** for pad layers that may double the piano harmony |
| **Section Leader / Ear Training** | Solo target stem + **Drums** together | Mute remaining melodic instruments | Hearing a single melodic part locked purely to Drums exposes rhythmic syncopation immediately |

### How to Judge Stem Quality & Minimize Artifacts

Whether you are testing Session Craft or comparing any vocal remover or stem splitter, skip sparse intros and test on a **dense chorus where vocals, kick, bass, and guitars stack tightly**:

1. **Test Vocal Removal (Karaoke / Instrumental Check):** Mute **Vocals** during a loud chorus and listen to snare cymbals and sustained guitars. Watch for metallic "underwater" phase warble or pumping when the singer enters and exits.
2. **Test Bass & Kick Separation:** Solo **Bass** on a bar where bass and kick strike together to hear how cleanly each bass attack separates from kick bleed. Then flip **Solo** off and **Mute Bass** — listen to the backing track to verify the bass dropped cleanly without hollowing out the kick drum.
3. **Compare at Matched Loudness:** Version `0.2.4` eliminates post-separation level drop so A/B toggling between full mix and separated stems reflects actual separation clarity instead of loudness bias.

### A/B Loop, Speed Slowdown & Key Changer Drills

![Session Craft waveform A/B loop practice view in the light studio theme.](https://images.hannes-software.com/assets/session-craft/screenshots/loop-practice-90d9c8c7e3.webp)

<sub><strong>Light studio mode</strong> — zoomed waveform A/B loop bracketing a tricky entrance, paired with independent speed percentage, semitone pitch shift, and harmonic progression context.</sub>

- **Set A one bar early (the pickup rule):** Place **A** at least one full bar before the phrase you want to drill and **B** just after the downbeat that closes it. If the entrance starts on an upbeat, pull **A** back far enough to hear the count-in clearly. Let the loop cycle twice to confirm there is no missing pickup or doubled beat.
- **Step tempo cleanly without changing pitch (Pro / Team):** Leave **Pitch** at `0 st` and drop **Speed** to `75%` — an eighth-note run at `120 BPM` plays back at an even `90 BPM` in the original concert key. Build muscle memory in `5%` increments (`75% → 80% → 85% → 90% → 100%`) without re-tuning your instrument.
- **Match a singer’s vocal range (Pro / Team):** Keep **Speed** at `100%` and shift **Pitch** in semitones (for example `-2 st` to move a song from `G` down to `F`, or `+1 st` to test capo positions) while monitoring the live chord readout.
- **Single-pass chord & key detection (Pro / Team):** Version `0.2.4` runs combined **chord & key detection** directly on local audio so chord labels stay aligned under the waveform playhead while you loop and transpose.

[Step-by-step vocal & stem quickstart →](https://hannes-software.com/session-craft/help/quickstart/) · [Remove bass & play along guide →](https://hannes-software.com/session-craft/help/workflows/)

### `.scraft` Projects vs. Exported Backing Tracks

![Session Craft backing-track export dialog for saving custom minus-one mixes.](https://images.hannes-software.com/assets/session-craft/screenshots/export-workflow-8bd1755310.webp)

<sub><strong>Backing-track export (Pro / Team)</strong> — select active stems, preserve current speed and pitch processing, optionally trim export to your A/B loop range, and render a standalone stereo WAV or MP3 for rehearsal devices.</sub>

| Rehearsal Scenario | Best File Format | Edition | Important Tip |
| --- | --- | --- | --- |
| Reopen stems, tweak faders, and refine A/B loops on desktop | **`.scraft` project** + audio folder | **Free Community Edition** | Store the original audio in a permanent song folder (not `Downloads`) before saving `.scraft` |
| Move a prepared practice session to a second laptop | **`.scraft` + original audio + generated stem folder** | **Free Community Edition** | Copy the entire song folder preserving its layout, and test soloing **Drums** on the second machine |
| Bring a stereo minus-one mix into a DAW or rehearsal PA | **Exported `WAV`** | **Professional / Team** | Renders your exact active stem mix, speed, pitch, and optional A/B loop bounds |
| Share a lightweight practice track for a phone or portable player | **Exported `MP3`** *(falls back to `WAV` if MP3 encoder unavailable)* | **Professional / Team** | Ideal for emailing bandmates a transposed karaoke or drumless rehearsal mix |

[Read the full `.scraft` project portability & recovery guide →](https://hannes-software.com/session-craft/help/overview/)

---

## Mixing Stems in Your DAW with `SessionCraft.vst3`

Unlike web-only splitters that force you to download six separate ZIP stems and drag them manually onto tracks every time you switch songs, the direct desktop installer bundles **`SessionCraft.vst3`** natively across Windows, macOS, and Linux — **included in free Community Edition**.

![Session Craft VST3 plugin mixing separated audio stems inside a DAW host.](https://images.hannes-software.com/assets/session-craft/screenshots/vst3-plugin-87fdcdaa75.webp)

<sub><strong>`SessionCraft.vst3` inside a DAW</strong> — follow host transport, inspect the synced waveform loop, and automate individual stem levels directly inside your recording project.</sub>

### Quick DAW Integration Workflow

1. **Install & scan VST3:** Install Session Craft using the direct desktop package (see platform paths under Downloads below) and trigger a VST3 plugin rescan in your DAW.
2. **Insert `SessionCraft.vst3` on a track:** Add it to an audio/instrument track in **REAPER**, **Cubase**, **Ableton Live**, **FL Studio**, **Bitwig Studio**, or **Ardour**.
3. **Sync & automate:** Load your separated session, lock playback to your DAW transport, and write automation lanes for **Vocals**, **Drums**, **Bass**, **Guitar**, **Keyboard**, and **Other** (for example, bringing guide vocals up on verses and automating them down on choruses while tracking live takes).
4. **Master bus finishing (v0.2.4):** In the standalone app, jump directly from the master output into **[Bus Forge](https://hannes-software.com/bus-forge/)** when you want to shape glue compression, EQ, and limiting on your rehearsal bus.

---

## Community Edition vs. Optional Licensed Workflows

**Session Craft Community Edition is free to download and use** on full-length songs with no account, no cloud upload limits, and no trial countdown. Optional licensing (`Professional` for 1 computer or `Team` for 3 seats) unlocks time/pitch processing, harmony analysis, and backing-track export when your workflow needs them.

| Capability | Free Community Edition | Optional Licensed (Professional / Team) |
| --- | :---: | :---: |
| Local `MP3`, `WAV`, and `FLAC` import | ✅ Included | ✅ Included |
| **Full-song 6-stem separation** offline (Vocals, Drums, Bass, Guitar, Keyboard, Other) | ✅ Included | ✅ Included |
| Automatic tempo detection on drop & loudness-matched post-split mixer (v0.2.4) | ✅ Included | ✅ Included |
| Real-time 6-fader Solo / Mute rehearsal console | ✅ Included | ✅ Included |
| Precision waveform A/B phrase looping | ✅ Included | ✅ Included |
| Save & reopen `.scraft` practice projects | ✅ Included | ✅ Included |
| Bundled **`SessionCraft.vst3`** DAW plugin (Windows, macOS, Linux) | ✅ Included | ✅ Included |
| **Independent speed and pitch control** (slowdowner & audio key changer) | — | ✅ Unlocked |
| Combined **chord & key detection** directly from local audio | — | ✅ Unlocked |
| Export custom stereo **`WAV` / `MP3` backing tracks** (with stem mix, speed/pitch & A/B trim) | — | ✅ Unlocked |

> [!NOTE]
> **Local processing vs. license checks:** All audio decoding, 6-stem AI separation, playback, looping, and project storage run **100% locally on your computer** with zero cloud audio uploads. Community Edition needs no internet connection or account. Optional website license keys require an internet connection for initial activation and periodic license verification. [Compare desktop editions on hannes-software.com →](https://hannes-software.com/session-craft/license/)

---

<div id="downloads"></div>

## Download Session Craft 0.2.4

Session Craft Community Edition is free to download and use.

- **Linux x64 (AppImage)** [session-craft-0.2.4-linux-x64.AppImage](https://github.com/hannes-wan/session-craft-official/releases/download/v0.2.4/session-craft-0.2.4-linux-x64.AppImage) · 249.0 MiB
- **macOS universal** [session-craft-0.2.4-macos-universal.dmg](https://github.com/hannes-wan/session-craft-official/releases/download/v0.2.4/session-craft-0.2.4-macos-universal.dmg) · 409.9 MiB
- **Windows x64** [session-craft-0.2.4-windows-x64-setup.exe](https://github.com/hannes-wan/session-craft-official/releases/download/v0.2.4/session-craft-0.2.4-windows-x64-setup.exe) · 268.5 MiB

[SHA-256 checksums](SHA256SUMS) · [Installation help](https://hannes-software.com/session-craft/download/)

<details>
<summary><strong>Platform Installation, VST3 Paths & SHA-256 Checksum Verification (Click to Expand)</strong></summary>

<br>

Every official release ships with a complete [`SHA256SUMS`](SHA256SUMS) manifest so you can verify your installer before running it:

- **Windows (`x64` `.exe`):** Guided NSIS installer for `Windows 10` / `Windows 11` (also published separately on the Microsoft Store; direct installer bundles standalone + `SessionCraft.vst3` to `%LOCALAPPDATA%\Programs\Common\VST3` or your selected VST3 folder). Verify via PowerShell:
  `Get-FileHash .\session-craft-*-windows-x64-setup.exe -Algorithm SHA256`
- **macOS (`Universal` `.dmg` — Apple Silicon & Intel):** Open the signed, notarized DMG, drag **Session Craft** to **Applications**, and copy `SessionCraft.vst3` into `/Library/Audio/Plug-Ins/VST3` for DAW hosts. Verify via Terminal:
  `shasum -a 256 -c SHA256SUMS --ignore-missing`
- **Linux (`x64` `.AppImage`):** Portable bundle for mainstream `x64` distros (`glibc 2.35+`, PipeWire / PulseAudio / ALSA). Extract `usr/lib/vst3/SessionCraft.vst3` into `~/.vst3/` for native Linux DAWs (REAPER, Bitwig, Ardour). Verify and launch via Terminal:
  `sha256sum -c SHA256SUMS --ignore-missing && chmod +x session-craft-*.AppImage && ./session-craft-*.AppImage`

</details>

---

## Troubleshooting, Architecture & Privacy

<details>
<summary><strong>Troubleshooting Matrix — Stems, Projects, Audio & VST3 Setup (Click to Expand)</strong></summary>

<br>

| Symptom | What to Check First | Exact Fix |
| --- | --- | --- |
| **Reopened `.scraft` project plays only the full mix** | Original song & generated stem folder paths | Solo **Drums** to test; if isolated drums won’t play, verify the original audio file and generated stem directory remain in their original folder layout (or on the mounted external drive), then reopen `.scraft`. |
| **Muting Bass makes the kick drum sound thinner** | Low-frequency kick/bass overlap in dense mixes | Instead of hard-muting **Bass**, leave **Bass** slightly audible (`-14` to `-18 dB`) or raise **Drums** slightly while rehearsing at full instrument volume. |
| **Muting Vocals also removes backing harmonies** | Lead + backing voices sharing the **Vocals** stem | Bring the **Vocals** fader up slightly as a low guide mix instead of hard-muting so harmonic cues stay audible. |
| **Sustained synth bass or horns still play when Bass/Guitar are muted** | Content assigned to **Other** | Solo **Other** first to check what lives on that stem before lowering it, since synth pads, horns, and ambient room tails often sit there. |
| **DAW does not show `SessionCraft.vst3`** | VST3 scan paths or Store-only install | Confirm you installed the direct desktop package, verify `SessionCraft.vst3` sits in your DAW’s scanned VST3 path, and run a full plugin rescan. |
| **MP3 export option unavailable** | Local MP3 encoder availability | Choose **WAV** export for lossless rehearsal audio, which always renders directly without external codecs. |
| **Linux AppImage won’t open on double-click** | Execute bit or missing `libfuse2` | Run `chmod +x session-craft-*.AppImage && ./session-craft-*.AppImage`, or append `--appimage-extract-and-run` on minimal distros without FUSE 2. |

</details>

<details>
<summary><strong>Under the Hood — Local HTDemucs AI, BTC-170 Harmony & Privacy Architecture (Click to Expand)</strong></summary>

<br>

- **Native Rust + `egui` studio runtime:** Built in native Rust (`ecomp-core` + `egui`) with zero Electron or Chromium WebView overhead, supporting crisp HiDPI scaling and both dark and light studio themes.
- **Bundled local AI models:** Ships self-contained 6-stem **HTDemucs** separation (`Vocals`, `Drums`, `Bass`, `Guitar`, `Keyboard`, `Other`), **BTC-170** harmony analysis for combined chord & key detection, and real-time phase-vocoder speed and pitch processing inside one unified engine shared by the standalone app and `SessionCraft.vst3`.
- **Privacy-first local audio workflow:** Your recordings, separated stem caches, and `.scraft` projects stay strictly on your local storage — never uploaded to third-party servers, never used for model training, and never gated behind cloud account queues.
- **Third-party notices:** Complete component attributions and license disclosures ship inside every installer and in [LICENSE.md](LICENSE.md).

</details>

---

## Frequently Asked Questions

<details open>
<summary><strong>1. What are the best free software options for separating music stems offline?</strong></summary>

<br>

If you want a **free audio stem splitter** that runs locally without uploading tracks to the cloud, **Session Craft Community Edition** separates full-length `MP3`, `WAV`, and `FLAC` songs into **6 stems** (Vocals, Drums, Bass, Guitar, Keyboard, Other) right on Windows, macOS, and Linux — and pairs that separation with a real-time solo/mute mixer, A/B phrase looping, `.scraft` project saves, and the bundled `SessionCraft.vst3` DAW plugin. By contrast, cloud services such as Moises and LALAL.AI require uploading songs and account quotas, while Ultimate Vocal Remover (UVR) focuses on manual model downloads and offline batch rendering rather than live rehearsal mixing.

</details>

<details open>
<summary><strong>2. What should I look for in a good vocal remover to minimize artifacts and preserve instrumental quality?</strong></summary>

<br>

Look for **6-stem separation** (splitting Vocals away from Guitar and Keyboard separately rather than dumping everything into one "Instrumental" bucket), **matched pre/post-split loudness** so you judge separation honestly, and a **continuous fader** rather than a binary vocal-off switch. In practice, test any vocal remover on a dense chorus with cymbals and backing harmonies: listen for metallic phase warble when muting **Vocals**, and dial in a `-15 dB` guide vocal when backing harmonies sit tightly inside the lead stem.

</details>

<details open>
<summary><strong>3. What features should I look for in slow downer software for musicians?</strong></summary>

<br>

An effective musician’s slow-downer combines four things in one window: **independent speed and pitch control** (so slowing a `120 BPM` solo to `75%` keeps concert pitch locked), **stem muting/soloing** (so you can turn down the original instrument and play in the pocket), **bar-accurate A/B looping** with room for pickups, and **saved session recall** so you don’t rebuild your loop every day. Session Craft puts stems, A/B loops, and `.scraft` saves in free Community Edition, and unlocks independent speed/pitch slowdown, chord & key detection, and WAV/MP3 export in optional Professional and Team licenses.

</details>

<details>
<summary><strong>4. Is the stem splitter really free on full-length songs?</strong></summary>

<br>

Yes. **Session Craft Community Edition is free to download and use** with no 30-second cap and no monthly file quota. You get local `MP3`/`WAV`/`FLAC` import, **full-song 6-stem separation**, the 6-fader solo/mute mixer, A/B phrase looping, `.scraft` project save/reopen, automatic tempo detection, and `SessionCraft.vst3` at no cost and with no account.

</details>

<details>
<summary><strong>5. Can I speed up or slow down audio without changing pitch, or use Session Craft as a music key changer?</strong></summary>

<br>

Yes — **independent speed and pitch control** (both time-stretching without pitch shift and semitone key transposition for singers or alternate tunings) is included in **Professional** and **Team**. Want to test slowing a short audio clip or shifting song key right in your browser before installing? Try our free online **[Audio Speed & Pitch Changer](https://hannes-software.com/tools/audio-speed-pitch-changer/)**.

</details>

<details>
<summary><strong>6. Can Session Craft find chords and musical key from an audio file?</strong></summary>

<br>

Yes — **Professional** and **Team** include local single-pass **chord & key detection** directly from your audio file, displaying synchronized chord regions above the waveform playhead while you loop and practice. That audio harmony analysis is a desktop Pro capability inside Session Craft (and stays strictly local on your machine).

</details>

<details>
<summary><strong>7. How does Session Craft compare to Moises, LALAL.AI, and Ultimate Vocal Remover (UVR)?</strong></summary>

<br>

Moises and LALAL.AI process audio on remote cloud servers under account limits and subscriptions; UVR runs locally for manual model comparison and batch file exports without a live loop deck or DAW VST3 plugin. Session Craft combines 100% local 6-stem separation, live rehearsal mixing, A/B loops, `.scraft` project saves, and `SessionCraft.vst3` in one native desktop app. Read our detailed **[offline stem splitter comparison guide](https://hannes-software.com/session-craft/help/compare-offline-stem-splitters-and-slowdowners/)**.

</details>

<details>
<summary><strong>8. Is `SessionCraft.vst3` included in the free Community Edition download?</strong></summary>

<br>

Yes. The direct desktop installers for Windows, macOS, and Linux include `SessionCraft.vst3` alongside the standalone app. Load it on a DAW track in REAPER, Cubase, Ableton Live, FL Studio, Bitwig, or Ardour to sync separated stems to your project transport and automate stem faders.

</details>

<details>
<summary><strong>9. How do I remove bass or drums from a song to make a play-along track?</strong></summary>

<br>

Import your local song, run 6-stem separation, and mute **Bass** (leaving **Drums** active so the kick keeps your groove locked) or mute **Drums** (boosting **Bass** slightly for a clear rhythmic anchor). Save the setup as a `.scraft` project for free, or use **Professional / Team** to export a standalone stereo `WAV` or `MP3` minus-one backing track. See our step-by-step **[bass removal and play-along guide](https://hannes-software.com/session-craft/help/workflows/)**.

</details>

<details>
<summary><strong>10. Does Session Craft upload my recordings to the cloud?</strong></summary>

<br>

No. Audio decoding, 6-stem neural separation, mixing, looping, harmony analysis, and `.scraft` project saving run completely offline on your computer. Unreleased demos, teaching repertoire, and studio stems never leave your drive.

</details>

<details>
<summary><strong>11. How do I move a saved `.scraft` practice mix to another computer?</strong></summary>

<br>

Copy three things together while keeping their folder structure intact: the `.scraft` project file, the original audio recording, and the generated stem folder. Open the `.scraft` file on the second machine and solo **Drums** to confirm all six stems linked cleanly.

</details>

<details>
<summary><strong>12. Which audio file formats does Session Craft import and export?</strong></summary>

<br>

Session Craft imports local **`MP3`**, **`WAV`**, and **`FLAC`** files (and reopens **`.scraft`** practice sessions). With **Professional** or **Team**, you can export custom minus-one mixes as stereo **`WAV`** or **`MP3`** (when an MP3 encoder is available), optionally trimmed to your A/B loop range with active speed and pitch settings baked in.

</details>

<details>
<summary><strong>13. Need to cut an audio clip or find BPM/key quickly in a browser?</strong></summary>

<br>

For quick one-off browser utilities without installing desktop software, use our free, ad-free web tools: **[Audio Speed & Pitch Changer](https://hannes-software.com/tools/audio-speed-pitch-changer/)**, **[Free Audio Cutter](https://hannes-software.com/tools/audio-cutter/)**, and **[BPM & Key Finder](https://hannes-software.com/tools/bpm-key-finder/)**.

</details>

---

## Explore More Offline Music Apps & Free Web Tools

Every app in the Hannes Software suite runs **100% locally** on Windows, macOS, and Linux with zero subscription lock-in:

| Tool | What It Does | Link |
| --- | --- | --- |
| **LowEnd Forge** | Offline AI bass isolation & 4-/5-string editable bass tab generator | [hannes-software.com/lowend-forge/](https://hannes-software.com/lowend-forge/) |
| **Backbeat Forge** | Offline drum transcription to five-line percussion sheet music & MIDI | [hannes-software.com/backbeat-forge/](https://hannes-software.com/backbeat-forge/) |
| **Keys Forge** | Offline AI piano audio-to-sheet-music & MIDI transcription | [hannes-software.com/keys-forge/](https://hannes-software.com/keys-forge/) |
| **Practice Rack** | Offline guitar amp sim, cabinet IRs, pedalboard & phrase looper (VST3/AU) | [hannes-software.com/practice-rack/](https://hannes-software.com/practice-rack/) |
| **Bus Forge** | Mix-bus dynamics, EQ & mastering processor (linked from Session Craft master output) | [hannes-software.com/bus-forge/](https://hannes-software.com/bus-forge/) |
| **Free Browser Audio Tools** | [Audio Speed & Pitch Changer](https://hannes-software.com/tools/audio-speed-pitch-changer/) · [Audio Cutter](https://hannes-software.com/tools/audio-cutter/) · [BPM & Key Finder](https://hannes-software.com/tools/bpm-key-finder/) · [Online Metronome](https://hannes-software.com/tools/online-metronome/) | [All Web Tools](https://hannes-software.com/tools/) |

---

## System requirements

- **Windows:** Windows 10 or Windows 11 on x64.
- **Linux:** a mainstream x64 distribution with glibc 2.35 or newer, such as Ubuntu 22.04+, Debian 12+, Fedora, or openSUSE. New releases ship as AppImage.
- **macOS:** a current 64-bit macOS release.

## Community, Support & Legal

[Session Craft help](https://hannes-software.com/session-craft/help/) · [Report a bug](https://github.com/hannes-wan/session-craft-official/issues/new?template=bug_report.yml) · [Private support](mailto:support@hannes-software.com) · [Security reports](SECURITY.md)

Hannes Software publishes Session Craft installers here. The [software license](LICENSE.md) covers use and redistribution.
