# Kayon Studio

### Small, focused apps for the browser and the Mac

[Website](https://kayonstudio.com) · [PiP Cue](https://kayonstudio.com/pip-cue) · [Dynamic Deck](https://kayonstudio.com/dynamic-deck)

---

Kayon Studio is where my side projects live. I design, ship and support each app myself: product design, the website, store listings and launch. The code is written with AI coding tools under my direction, and I test and release every build.

| App | Platform | Status |
|---|---|---|
| [PiP Cue](#pip-cue) | Chrome, Brave, Edge, Arc, Vivaldi | Live on the Chrome Web Store |
| [Dynamic Deck](#dynamic-deck) | macOS 14 or later | Coming soon |

---

## PiP Cue

<img src="./assets/pip-cue-icon.png" alt="PiP Cue icon" width="64" height="64" />

**Picture-in-Picture for YouTube and every video, with live captions, transcripts in 100+ languages, A-B loop and saved moments.**

[![Chrome Web Store](https://img.shields.io/chrome-web-store/v/ceheblgmggejkiggkaldojaoeomaeoin?label=Chrome%20Web%20Store&color=F64B4B)](https://chromewebstore.google.com/detail/pip-cue-picture-in-pictur/ceheblgmggejkiggkaldojaoeomaeoin)
[![Users](https://img.shields.io/chrome-web-store/users/ceheblgmggejkiggkaldojaoeomaeoin?label=users&color=2eb872)](https://chromewebstore.google.com/detail/pip-cue-picture-in-pictur/ceheblgmggejkiggkaldojaoeomaeoin)
[![Rating](https://img.shields.io/chrome-web-store/rating/ceheblgmggejkiggkaldojaoeomaeoin?label=rating&color=F4B400)](https://chromewebstore.google.com/detail/pip-cue-picture-in-pictur/ceheblgmggejkiggkaldojaoeomaeoin)

[Install from the Chrome Web Store](https://chromewebstore.google.com/detail/pip-cue-picture-in-pictur/ceheblgmggejkiggkaldojaoeomaeoin) · [Full documentation](https://github.com/cmd-naveen/Pip-cue-public) · [Website](https://kayonstudio.com/pip-cue)

![PiP Cue website](./assets/pip-cue-site.jpg)

### What it does

- **Three Picture-in-Picture modes.** Standard (a small native floating window), Cinematic (full controls, captions, speed and looping) and Captions Only (just the subtitle line floating on top).
- **Live transcript with translation.** The full transcript in a docked sidebar, translated into 100+ languages. Click a line to jump to that moment, or search the whole script.
- **A-B loop below 1x speed.** Mark a start and an end, pick a speed from 0.25x to 2x, and the segment repeats with the pitch unchanged.
- **Send to NotebookLM.** One click sends the transcript to NotebookLM as a study source.
- **Timestamped bookmarks.** Save the exact second of a video and resume it later, synced across devices with optional sign-in.
- **Works beyond YouTube.** Any site with an HTML5 video player.

### How it is built

- Chrome extension on **Manifest V3**, using the **Document Picture-in-Picture API** for the custom floating window.
- Transcripts are fetched and held in the browser. Nothing about what you watch is sent to a PiP Cue server.
- Optional sign-in syncs bookmarks to **Supabase** with row-level security, so each user can read only their own data.
- No tracking, analytics, ads or remote code. All JavaScript ships inside the extension.
- Website built with **Next.js, React and Tailwind CSS**, including feature, comparison and audience pages written for search.

### Launch and growth

- Shipped the full lifecycle: Chrome Web Store submission, store assets, website, changelog and support.
- Launched on Product Hunt.
- 845 installs in the 30 days to 6 December 2026, up 169% on the previous 30 days.

---

## Dynamic Deck

<img src="./assets/dynamic-deck-icon.png" alt="Dynamic Deck icon" width="64" height="64" />

**Turns the MacBook notch into a deck of live tools. Everything in reach, right under your camera.**

[Website](https://kayonstudio.com/dynamic-deck) · Coming soon

![Dynamic Deck](./assets/dynamic-deck-hero.jpg)

| Home deck | Now Playing with synced lyrics | AI-agent approvals |
|---|---|---|
| ![Home deck](./assets/dynamic-deck-home.jpg) | ![Now Playing](./assets/dynamic-deck-now-playing.jpg) | ![AI-agent approvals](./assets/dynamic-deck-agents.jpg) |

### What it does

Dynamic Deck puts 20 tools in the notch. On a Mac without a notch, or on an external display, a virtual notch appears at the top of the screen.

**Free, forever**

| Tool | What it does |
|---|---|
| Now Playing | Album art, controls and a seek bar for Music, Spotify and the browser |
| Timer and stopwatch | Presets, Pomodoro mode and an alarm |
| Drop Shelf | Park files at the top of the screen and drag them out later |
| AirDrop | Drop a file on the AirDrop zone to send it |
| Calendar | Agenda, a 5-minute heads-up and one-click Join for Meet, Zoom, Teams and Webex |
| Calls and mic | Shows which apps are using the mic, with mute and hang-up |
| Battery Hub | Battery for the Mac, AirPods, mouse and keyboard, with low-battery alerts |
| Camera Mirror | A camera preview that records nothing |
| Keep Awake | Stops the Mac sleeping during long downloads or calls |
| Downloads | Browser download progress with Cancel, then drag the file out |

**Pro, $10 once**

| Tool | What it does |
|---|---|
| Synced lyrics | Line-by-line lyrics with per-song timing |
| Flow | Named focus sprints, breaks, streaks and 7 soundscapes |
| File conversion | Images, PDF pages, video to audio and ZIP, all on the Mac |
| Teleprompter | A script under the camera, hidden from screen recording and screen share |
| Clipboard history | The last 20 copies, searchable and pinnable, with passwords skipped |
| Scratchpad | One rich-text note, a glance away |
| Weather | Current conditions, hourly forecast, UV, wind and humidity |
| Reminders | Today's and overdue to-dos, ticked off in place |
| Live Stats | CPU and memory by the camera, disk and network inside |
| AI-agent approvals | Allow or deny commands from Claude Code, Codex, Copilot CLI, Cursor and Antigravity |

### AI-agent approvals

Leave a coding agent running in a terminal you can't see. When it wants to run a command, the notch shows the project and the exact command, and you choose Allow, Deny or hand it back to the terminal. Dynamic Deck never approves anything on its own. If you don't answer, the agent asks you itself.

### How it is built

- Native macOS app in **Swift 6**, with **SwiftUI** views on **AppKit** windows, built as a Swift package. Runs on macOS 14 Sonoma or later, universal for Apple silicon and Intel.
- One state hub publishes what every service is doing. A resolver picks the single activity to show, a layout engine computes the notch geometry, and a non-activating panel renders it without stealing focus.
- **Priority ladder.** Activities never collide: an active call outranks a focus session, which outranks timers, the Drop Shelf, Now Playing, downloads, weather and live stats.
- Apple frameworks throughout: EventKit for Calendar and Reminders, WeatherKit and CoreLocation for weather, Core Audio for levels and mic state, IOKit for power, and ImageIO, PDFKit and AVFoundation for on-device file conversion.
- A small Objective-C library, loaded at runtime, reads system media playback.
- Liquid Glass design: system materials, continuous corner curves and spring animations that respect Reduce Motion. The app icon is a Liquid Glass icon with light, dark, tinted and clear variants.
- No analytics or tracking. Clipboard history is held in memory only, and permissions are requested only when a feature is switched on.
- Quality gate: the full Swift test suite plus a release build with compiler warnings treated as errors.
- Distributed as a signed and notarized download, with a one-time Pro licence covering 2 Macs and a 7-day Pro trial.
