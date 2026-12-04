# Meeting Notes: manual verification checklist (Mac)

The end-to-end checks for the Mac app that the unit tests (`bash tests/run.sh`) can't do: permissions, real recording, languages, call detection and robustness. Use it before a release or after changes to recording, detection or the notes providers, by hand or as a brief for Claude Code. Fix bugs with minimal, targeted edits in `src/`; don't restyle or refactor. Rebuild with `bash install.sh` after changes.

## What the app does

A native SwiftUI menu bar + window app ("Meeting Notes", bundle id `se.frinkle.meetingnotes`) that:

1. Records a video call as two audio tracks: the microphone (`me.caf`) and system audio (`others.caf`), the mic via **AVAudioEngine** and system audio via a **Core Audio process tap** (`CATapDescription` + `AudioHardwareCreateProcessTap` in a private aggregate device, excluding the app's own sound). No BlackHole, virtual driver or Screen Recording permission.
2. **Auto-detects calls**: polls Core Audio process objects every 2 s (`kAudioHardwarePropertyProcessObjectList` / `kAudioProcessPropertyIsRunningInput`) to see which app has the mic open. After 4 s it shows a floating "Meeting detected" panel (Start notes / Not now / Never for this app), or starts automatically if that setting is on. Auto-stops 5 s after the triggering app goes quiet (mic released and no sound playing; at most 60 s while it still plays sound).
3. On stop: converts tracks to 16 kHz WAV with `afconvert`, transcribes each locally with **whisper.cpp** (`whisper-cli`, model `~/.meetnotes/ggml-large-v3-turbo.bin`, optional Silero VAD `~/.meetnotes/ggml-silero-v5.1.2.bin`), merges them into a timestamped transcript labelled with the user's name vs "Others" (using each track's start offset).
4. Writes notes with the selected provider: the **built-in model** (the default: Gemma 3 4B run by the bundled `llama-completion`, see `src/BuiltIn.swift`), **Claude Code** (`claude -p` with `ANTHROPIC_API_KEY` removed from the environment so it uses the Claude subscription, not API billing), **Codex** (`codex exec`) or **Ollama** (`/api/chat`). The audio is deleted once the transcript is ready unless Keep audio recordings is on.
5. Window: sidebar list of meetings, detail view with Notes / Transcript tabs, rename, copy, regenerate, redo, show in Finder, trash, status/progress and retry on failure. Settings sheet: name, language (auto/sv/da/en), auto-detect, auto-start, auto-stop, open at login (SMAppService), output folder, keep audio, ignored apps, dependency checks, links to privacy panes.

Output per meeting: `~/Documents/Meetings/<yyyy-MM-dd HHmm> <title>/` (changeable in Settings) containing `meta.json` (title, created, status, error, app, lang, offsets, duration), `transcript.md`, `notes.md`, and `me.wav` / `others.wav` only when Keep audio recordings is on.

## Files

| File | Responsibility |
|---|---|
| `install.sh` | Checks deps, installs whisper-cpp (brew) and llama.cpp or the selected notes CLI if missing, downloads models (Whisper, Silero VAD and, for the built-in model, Gemma 3 4B), compiles with `swiftc -parse-as-library -swift-version 5 -target <arch>-apple-macos15.0`, builds the .app bundle + Info.plist + icon, ad-hoc codesigns, installs to /Applications, resets TCC entries, opens the app |
| `makeicon.swift` | Renders the app icon PNG (cosmetic; failure is ignored) |
| `src/App.swift` | `@main` app, `Window` + `MenuBarExtra` scenes, AppDelegate (keeps running when window closes; finishes recording safely on quit) |
| `src/Model.swift` | Settings keys/defaults, `Meta`/`Meeting`, `Store` (folder I/O), `AppModel` (start/stop, retry, rename, trash, detection tick loop) |
| `src/Recorder.swift` | AVAudioEngine mic + Core Audio process tap, writes `.caf` per track, returns track start offsets |
| `src/MicMonitor.swift` | Which processes are using the mic, helper-process grouping, system-process filtering |
| `src/Pipeline.swift` | Tool discovery (GUI apps lack shell PATH), process runner, afconvert, whisper, transcript merge, notes via the built-in model, Claude, Codex or Ollama |
| `src/BuiltIn.swift` | The built-in notes model (Gemma 3 4B with `llama-completion`), prompts and chunking shared with `ios/MeetingCore` |
| `src/CallInfo.swift` | Meeting name from the browser's call tab |
| `src/MicRecorder.swift` | Microphone-only capture when call audio isn't available |
| `src/Setup.swift`, `src/SetupView.swift` | First-run setup window: permissions, downloads, installing and signing in to the notes providers |
| `mcp/main.swift` | Read-only MCP server |
| `src/Views.swift` | All SwiftUI views, Markdown renderer, settings, floating prompt panel |

## Verification steps

### 1. Build
- `bash install.sh` from the repository folder
- Fix any compile errors. Warnings about Sendable/concurrency are acceptable; errors are not.
- Confirm the app launches, the menu bar waveform icon appears, and the window opens.

### 2. Dependencies
- `whisper-cli --help` works; check whether it supports `--vad` and `-vm` (the pipeline falls back without VAD if that run fails, verify the fallback works).
- Model files exist in `~/.meetnotes/` with sensible sizes (~1.6 GB for the main model).
- With Claude as the provider: `env -u ANTHROPIC_API_KEY claude -p "say OK"` works (logged in via subscription).
- In the app's Settings > Setup, the checks for the selected provider are green.

### 3. Permissions
- On first launch the app should request Microphone; the first recording should request System Audio Recording (listed under Screen & System Audio Recording > System Audio Recording Only). Confirm both prompts appear, that Screen Recording is never requested, and that `others.caf` has sound after granting.
- Confirm denying permissions produces a clear banner rather than a crash or silent failure.

### 4. Recording + transcript
- Manual test: press Start, play speech from another app (e.g. a YouTube video or `say -v Alva "Hej, det här är ett test"` in Terminal) while also speaking into the mic, stop after ~60 s.
- Verify: `me.caf`/`others.caf` are created and non-empty during recording; after stop they become `me.wav`/`others.wav` (16 kHz mono); `transcript.md` contains lines for both the user's name and "Others" in the correct time order.
- Check the track offsets in `meta.json` are plausible and the merged timestamps make sense.
- Test Swedish, Danish and English speech; check auto language detection and the fixed-language setting.
- Verify the app's own sounds (prompt sound) are excluded from the recording (`excludesCurrentProcessAudio`).
- Check behaviour if the audio device changes mid-recording (e.g. plug/unplug headphones). Current code skips buffers whose format differs from the first; verify this doesn't silently lose the rest of the call. If it does, fix it (e.g. by resampling or rotating to a new file segment).

### 5. Notes
- `notes.md` is created with Summary / Decisions / Action items / Open questions / Key points, in the meeting's language, with no en or em dashes.
- With Claude: confirm it ran on the subscription (no API key used).
- Break it deliberately (e.g. temporarily point `claudePath` default at a non-existent file: `defaults write se.frinkle.meetingnotes claudePath /nope`) and confirm a "failed" status with a useful error and a working Retry. Restore with `defaults delete se.frinkle.meetingnotes claudePath` and rerun `install.sh` or retry.
- "Regenerate notes" reuses the transcript; "Redo transcript and notes" re-runs whisper. Note: after the first run the `.caf` files are deleted and the `.wav` files are kept only with Keep audio recordings on; verify redo works from the `.wav` files, and is unavailable without them.

### 6. Auto-detection
- With the app idle, join a real or test call in Zoom, Teams, Google Meet (Chrome and Safari), and FaceTime if available. The prompt should appear within ~6 s (4 s after the mic opens, polled every 2 s), naming the right app (Chrome helper processes should show as "Google Chrome").
- Check it does NOT trigger for: Siri/dictation, the app itself, apps on the ignored list.
- "Not now" should suppress the prompt until that app releases and reopens the mic.
- "Never for X" adds to the ignored list (visible and removable in Settings).
- Auto-start setting: recording starts without a prompt.
- Auto-stop: leave the call; recording should stop ~5 s later and processing should begin. Verify it doesn't stop early during a call when the app closes the mic on mute (Zoom/Teams): sound still playing from the call app keeps the recording going, for up to 60 s.
- Manual stop while still in the call should not immediately re-prompt.

### 7. Robustness
- Quit the app during a recording: audio is saved, meeting shows "failed" with Retry, and Retry produces notes.
- Quit during transcription: on relaunch the meeting is marked interrupted with Retry.
- Long meeting (30+ min): memory stays reasonable, transcription time is acceptable, the notes provider handles the transcript length (the built-in model and Ollama summarize long meetings in parts).
- Window closed: app keeps running in the menu bar; reopen from the menu.
- Open at login toggle works.
- Change output folder in Settings: list reloads from the new folder.
- Rename, copy, show in Finder, move to Trash all work.

### 8. UI review
- Light and dark mode both look right.
- Markdown renders headings, bullets, nested bullets and bold correctly.
- Progress states (Recording / Transcribing / Writing notes / Failed) update live in both sidebar and detail.

## Report back

A short list: what passed, what you fixed (file + one line each), and anything still broken or untestable.

### Provider selection (Claude and Codex)
- Install with `bash install.sh --provider codex`; confirm Claude is not required. Repeat with `--provider claude`.
- Settings > Notes: switch providers, close/reopen Settings, confirm the selection persists.
- Check the selected CLI installation status and optional custom executable path.
- Use a synthetic transcript to regenerate notes with each authenticated CLI. Confirm Markdown output and provider-specific errors when logged out.
- Codex uses existing CLI authentication; verify the intended ChatGPT/API account before a live run.
- Verify Settings scrolls to every section at the standard window size.

### Local model (Ollama)
- `bash install.sh --provider ollama` on a Mac without Ollama: installs it with Homebrew, starts it, pulls `gemma3:12b`; Claude and Codex are not required.
- Settings > Notes: pick **Local model (Ollama)**, check the model and address fields and that the caption says nothing leaves the Mac.
- Settings > Setup: green "Local model ... ready". Stop Ollama (`brew services stop ollama`): shows "Ollama not running" with the start command. Set the model to one not pulled: shows the `ollama pull` command. **Check again** updates it.
- Regenerate notes for a synthetic Swedish and a Danish meeting: Markdown notes in the meeting's language (headings too), no `<think>` text. Repeat with Ollama stopped and with a missing model: the meeting fails with the fix in the error, and Retry works after fixing.
- With Wi-Fi off, notes are still written.
- A long meeting (60+ minutes): all of it is summarized; past ~70 minutes the notes end with a line saying up to which time they cover.

### Built-in model (Gemma 3 4B)
- A fresh install (DMG, or `bash install.sh` with no saved provider) writes notes with the built-in model without any setup; no Claude, Codex or Ollama needed.
- Regenerate notes for a synthetic Swedish, Danish and English meeting: Markdown notes in the meeting's language, headings too, action items as checkboxes.
- A transcript of under 30 words gets a short note instead of invented notes.
- **Stop** next to "Writing the notes" ends `llama-completion` at once; **Retry** writes the notes from the saved transcript.
- A long meeting (60+ minutes) is summarized in parts and combined; memory stays around 3.5 GB while it writes.
- With Wi-Fi off, notes are still written.
