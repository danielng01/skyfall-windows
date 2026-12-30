# Skyfall for Windows • 0.1.0 Preview

A native Windows adaptation based on the original
[Skyfall](https://github.com/PycKamil/skyfall) project
created by Kamil Pyć.

Built with C/C++, Win32, Direct3D 11, Direct2D and DirectWrite.
Designed for Windows 10 version 1607 or later and Windows 11 (x64).

A lightweight AI assistant for desktop automation, local AI
inference and voice control.

![Skyfall for Windows](img/1.png)

![Skyfall for Windows in action](img/2.png)

## Project status and relationship to Skyfall

This project is an independent Windows adaptation based on the
original Skyfall project.

Although both projects share the same vision, their architectures
and implementations are fundamentally different.

The original Skyfall uses Swift and native macOS frameworks,
while this project uses C/C++ and native Windows APIs.

The two codebases are not directly compatible, and this is not
an official Windows version maintained by the original author.

An initial attempt to bring Windows support into the original
repository was made through
[Pull Request #188](https://github.com/PycKamil/skyfall/pull/188).

The original author prefers a unified, monolithic project
with a shared core rather than separate platform-specific
implementations.

I respect this architectural decision.

Unfortunately, I currently lack the technical knowledge and
experience required to redesign both implementations around
a shared cross-platform core.

For this reason, Skyfall for Windows will continue development
as an independent project for now.

If someone with the necessary expertise manages to unify the
two architectures, I would be happy to collaborate and attempt
to merge the projects again.

The goal is not to compete with the original project, but to
bring its vision to Windows and make it accessible to more people.

I believe we can build something better by combining our efforts.

Contributions, ideas and collaboration are always welcome.

## Overview

The floating command bar and approval card use Direct3D 11,
Direct2D and DirectWrite.

Win32 handles input, window selection, settings and the
notification area.

The project is designed to work with local AI models and
native Windows accessibility and automation APIs.

## First run

1. Extract the complete ZIP. Run `smoke.bat` from Command
   Prompt to check the graphics path. It creates a hidden
   window, draws text and a blue background, reads pixels
   back from the D3D11 surface and checks the two dialog
   resources. It sends no desktop input.

2. Run `build\Skyfall.exe`. The included binary is unsigned.
   Click the blue star for the menu. Drag an empty part of
   the panel to move it. Choose **Reset position** to recenter.

3. Try `open notepad`. Inspect the proposed step and choose
   **Allow once**. If the modern Notepad app is unavailable,
   open an editor manually.

4. Click in a blank document and press **Ctrl+Space**.
   Check the target button, then enter
   `type Hello from Skyfall`.
   Click **Review full text**, close the details dialog and
   choose **Allow once**. Inspect the result.
   To avoid any changes use **Just show me** instead.

5. For a permanent preview-only mode, open **Settings**
   and check **Just show me**. To exit the process choose
   **Quit Skyfall** from the star or tray menu.
   Escape hides the idle bar.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+Space | Cancel the current request and focus the text box |
| Ctrl+Alt+V | Listen for one request, with a 20-second timeout |
| Ctrl+Alt+Esc | Stop the current request |
| Esc | Dismiss the card or hide the idle bar |

If another application owns a shortcut, use the bar and tray menu.

The target picker pins an open window until you choose
**Follow active window**.

A minimized or inaccessible window may need to be restored first.

## Local commands

The following examples require no AI service.

### Open applications

- `open notepad`
- `open calculator`
- `open explorer`
- `open paint`

### Keyboard input

- `type Hello`
- `press enter`
- `press tab`
- `press escape`

### Common actions

- `copy`
- `paste`
- `select all`
- `find`
- `save`
- `undo`
- `new tab`
- `address bar`

### Mouse and navigation

- `scroll up`
- `scroll down`
- `click Save` (unique accessible name)

The full shortcut list is in `src/core.c`.

Key combinations depend on the target app.

An unmatched request may use Ollama.

A requested click may move the real mouse.
The blue ring marks the proposed point.

Move the bar if it covers the target.

## AI and speech

### Local AI with Ollama

Start your local [Ollama](https://ollama.com/) installation.

Run:

```bat
ollama list
```

Enter an installed model name in Settings.

The initial model name is:

```text
gemma4:e4b
```

Model weights, Ollama and speech packs are separate.
Skyfall does not automatically download them.

Example requests:

- What controls are visible in this window?
- Find the Save button.

For visual grounding, use an image-capable model and opt in
to screenshots in Settings.

### Local AI communication

The planner uses WinHTTP to contact only:

```text
127.0.0.1:11434
```

Using the following endpoints:

```text
/api/show
/api/chat
```

Proxies and redirects are disabled.

Cloud names and recognized remote-model metadata are rejected.

Use a trusted local server and local model weights.

Skyfall cannot control forwarding or logging by a separate server.

Requests include:

- Window title
- Accessible names
- Recent steps
- Optional window screenshot

The optional JPEG is produced with PrintWindow, capped at
1280 pixels on its longest edge.

Some applications return a blank image.

Password elements are skipped in the UI Automation walk,
but images and other labels can still contain secrets.

### Voice recognition

Voice uses the installed Windows desktop SAPI recognizer
and default audio input.

Recognition availability and language depend on installed
desktop speech engines.

Dictation is one utterance per activation.

### Text-to-speech

The optional spoken response uses the system SAPI voice.

Speech alone cannot approve actions.

## Action limits

- Each action requires a physical approval.

- The model may suggest a click, a single line of text,
  a listed key, a scroll or a reply.

- Only the explicit offline open command launches one
  of the four listed applications.

- A plan is limited to six approved steps in one target window.

- Each model step rereads the window.

- Repeated consecutive identical model actions other than
  scrolling stop the plan.

- The card can show the full text through **Details**.

- Skyfall checks window identity, process, title and
  foreground before input.

- Keyboard actions check focus.

- Clicks check bounds, window coverage and sampled pixels.

Changing interfaces and focus races can still cause mistakes.

Do not approve sensitive actions or commands that you do
not understand.

**Stop** discards outstanding results. It cannot retract
input already sent or immediately interrupt a blocked
Windows provider or an Ollama request.

The application allows two outstanding workers.

## Privacy and settings

Settings live under:

```text
HKCU\Software\SkyfallWindows
```

The application does not write conversation history or
screenshots to disk.

Windows and installed services have their own storage policies.

## Build from source

### Requirements

- Windows 10 version 1607 or later, or Windows 11
- x64 architecture
- Visual Studio 2022 or newer
- Desktop development with C++ workload
- MSVC x64 tools
- Windows SDK

### Build

Open Command Prompt in the project directory and run:

```bat
build.bat
```

### Run tests

```bat
build.bat test
```

### Graphics smoke test

```bat
smoke.bat
```

### Run Skyfall

```bat
build\Skyfall.exe
```

### Clean build

```bat
build.bat clean
```

This removes local build products, including the bundled EXE.

The next build regenerates it.

### Linux cross-compilation

The optional Linux cross-build script:

```bash
./check.sh
```

Uses Python's `ziglang` 0.13.0 package as a C compiler
and resource compiler.

No Python or Zig installation is required to run the
Windows application.

## Technology stack

| Component | Technology |
| --- | --- |
| Programming language | C/C++ |
| Native Windows integration | Win32 |
| Graphics | Direct3D 11 |
| UI rendering | Direct2D |
| Text rendering | DirectWrite |
| Desktop accessibility | Windows UI Automation |
| HTTP communication | WinHTTP |
| Local AI inference | Ollama |
| Speech recognition | Windows SAPI |
| Text-to-speech | Windows SAPI |
| JSON parsing | cJSON |
| Build tools | MSVC / NMAKE |

## Validation and port scope

The initial x64 GUI executable was cross-compiled with
Zig 0.13.0 targeting Windows GNU, with warnings treated
as errors.

PE architecture, GUI subsystem, resources and imports
were inspected.

The 70 native command and policy checks passed under GCC
with AddressSanitizer and UndefinedBehaviorSanitizer.

Leak detection was disabled because the original sandbox
prevented it.

Wine failed during setup in the original sandbox.

The initial cross-compiled preview did not include
verification of the Windows application, MSVC/NMAKE build,
graphics smoke test, microphone, live Ollama calls or
end-to-end automation on a native Windows installation.

The application remains an experimental preview.

## Differences from the original Skyfall

The macOS Swift UI, Core AI model and Apple speech stack
have been replaced with native Windows implementations.

The Windows preview has a single floating window and
a manual model choice.

It currently omits the original:

- Setup wizard
- Model downloader
- Always-on wake word
- Persistent app permissions
- Timeline history
- Updater
- Custom cursor themes
- Multi-agent features
- Automatic cross-window workflows

Voice and AI behavior depend on your local models
and installed speech engines.

Original macOS benchmarks do not apply to this project.

## Contributing

Contributions are welcome.

Areas where help would be particularly valuable:

- Native Windows development
- C/C++ architecture
- Desktop automation
- Windows UI Automation
- Local AI inference
- Speech recognition
- Text-to-speech
- Performance optimization
- Memory optimization
- Cross-platform architecture
- Development of a shared core with the original Skyfall

If you have experience building cross-platform native
applications and believe the two projects can be unified,
please open an issue or submit a pull request.

I would be happy to work together and revisit the possibility
of merging with the original project.

This independent implementation is a starting point,
not necessarily the final architecture.

## Credits

The original Skyfall project and application icon are
created by Kamil Pyć and distributed under the MIT license.

Original repository:

https://github.com/PycKamil/skyfall

Initial Windows integration attempt:

https://github.com/PycKamil/skyfall/pull/188

The converted multi-size Windows icon comes from the
original source archive.

The included cJSON 1.7.19 parser carries its MIT notice
in both vendor files.

The original archive also contains a development command
transcript. It records build and verification work,
not user activity.

## License

MIT License.

See [LICENSE](LICENSE) for details.

All original copyright notices and third-party licenses
must be preserved.