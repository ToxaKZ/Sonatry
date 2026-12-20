![Sonatry · Local speech processing](.github/sonatry.svg)

**Transcribe a recording, find a sentence and play the audio behind it.** [Sonatry.Core](https://github.com/ToxaKZ/Sonatry.Core) is the Rust engine behind local speech recognition. Use it from a desktop app, a shared server, your own software or a Unity game.

[Try a recording](#transcribe-a-wav) · [Architecture](#how-the-pieces-fit) · [Desktop](https://github.com/ToxaKZ/Sonatry.NoteTaker#readme) · [Server](https://github.com/ToxaKZ/Sonatry.Server#readme) · [Unity](https://github.com/ToxaKZ/Sonatry.Unity#readme) · [All repositories](#choose-a-project) · [MIT](LICENSE)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/notetaker-dark.png">
  <img src=".github/notetaker-light.png" width="100%" alt="Sonatry NoteTaker showing a timestamped conversation about editing a podcast">
</picture>

*NoteTaker with a fictional podcast session. The speaker labels are part of the example data. The desktop interface is in Russian.*

## Choose a project

This repository is the guide to **Sonatry 0.2 alpha**. Each project below has its own source and build instructions. To try transcription, start with [Core and a WAV file](#transcribe-a-wav).

| I want to… | Start here |
| --- | --- |
| Record a meeting or import a WAV, take notes and export captions | [NoteTaker](https://github.com/ToxaKZ/Sonatry.NoteTaker#readme) · Avalonia desktop app |
| Share one engine and archive between a terminal, browser or MCP client | [Server](https://github.com/ToxaKZ/Sonatry.Server#readme) · TUI, CLI, Web, HTTP and MCP |
| Add speech to a game | [Unity](https://github.com/ToxaKZ/Sonatry.Unity#readme) · microphone input and a local recognition worker |
| See a game that uses it | [Genesis](https://github.com/ToxaKZ/Sonatry.Genesis#readme) · build and direct a tower defense squad by voice |
| Embed transcription or storage | [.NET](https://github.com/ToxaKZ/Sonatry.Net#readme) · [Node.js and TypeScript](https://github.com/ToxaKZ/Sonatry.Node#readme) |
| Change audio sources, segmentation or speech recognition | [Core](https://github.com/ToxaKZ/Sonatry.Core#readme) · Rust engine and C ABI |
| Store revisions, search transcripts and read audio ranges | [Data](https://github.com/ToxaKZ/Sonatry.Data#readme) · Rust, SQLite, FTS5 and PCM |
| Add a text processor, provider or meeting analysis | [Plugins](https://github.com/ToxaKZ/Sonatry.Plugins#readme) · .NET plugin API 3 and standard composition |

## Transcribe a WAV

Start in an empty folder on macOS with Apple silicon. Install Git, rustup, CMake and the Xcode Command Line Tools. Cargo uses the Rust version pinned in Core. This example uses a [public speech sample](https://github.com/ggml-org/whisper.cpp/tree/master/samples) and the multilingual [Whisper base model](https://huggingface.co/ggerganov/whisper.cpp). It needs no API key.

```sh
git clone https://github.com/ToxaKZ/Sonatry.Core.git
mkdir -p .local/models .local/audio
curl -fL https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-base.bin -o .local/models/ggml-base.bin
curl -fL https://raw.githubusercontent.com/ggml-org/whisper.cpp/master/samples/jfk.wav -o .local/audio/jfk.wav
echo '60ed5bc3dd14eea856493d334349b405782ddcaf0028d4b5df4088345fba2efe  .local/models/ggml-base.bin' | shasum -a 256 -c -
echo '59dfb9a4acb36fe2a2affc14bacbee2920ff435cb13cc314a08c13f66ba7860e  .local/audio/jfk.wav' | shasum -a 256 -c -
```

Both files should report `OK`. Run the example in a subshell so the next commands still start in the same folder.

```sh
(cd Sonatry.Core && cargo run --release --locked -p sonatry-core-ffi \
  --example transcribe -- ../.local/models/ggml-base.bin ../.local/audio/jfk.wav)
```

Look for `"state": "completed"` and a `segments` array with timestamps and text. For your own recording, use a PCM16 WAV at 16 kHz, mono or stereo.

## Open the desktop app

Continue in the same terminal with .NET SDK 10.0.403 installed. Keep the repositories side by side so the project references resolve.

```sh
for project in Data Net Plugins NoteTaker; do
  git clone "https://github.com/ToxaKZ/Sonatry.$project.git"
done
(cd Sonatry.Core && cargo build --release --locked -p sonatry-core-ffi)
(cd Sonatry.Data && cargo build --release --locked)
export SONATRY_CORE_LIBRARY="$PWD/Sonatry.Core/target/release/libsonatry_core.dylib"
export SONATRY_DATA_LIBRARY="$PWD/Sonatry.Data/target/release/libsonatry_data.dylib"
(cd Sonatry.NoteTaker && dotnet restore Sonatry.NoteTaker.slnx --locked-mode)
(cd Sonatry.NoteTaker && dotnet run --project src/Sonatry.NoteTaker -c Release --no-restore -- \
  --config "$PWD/../.local/desktop/sonatry.json" --model "$PWD/../.local/models/ggml-base.bin")
```

Choose **Импорт** and open `.local/audio/jfk.wav`. Select a transcript line to play the corresponding audio. [Live capture](https://github.com/ToxaKZ/Sonatry.Core/tree/HEAD/crates/audio-macos) also requires a helper and macOS permissions.

## How the pieces fit

```mermaid
flowchart LR
  Core["Sonatry.Core · Rust"] -->|C ABI| Net["Sonatry.Net"]
  Core -->|C ABI| Node["Sonatry.Node"]
  Core -->|Rust API| Worker["Sonatry.Unity worker"]
  Data[("Sonatry.Data · Rust")] -->|C ABI| Net
  Data -->|C ABI| Node
  Net --> Host["Sonatry.Net.Host"]
  Plugins["Sonatry.Plugins"] -->|Composition| Host
  Host --> Desktop["Sonatry.NoteTaker"]
  Host --> Server["Sonatry.Server"]
  Worker -->|Transcript| Unity["Unity package"]
  Unity --> Game["Sonatry.Genesis"]
```

**Speech and storage.** [Core](https://github.com/ToxaKZ/Sonatry.Core) turns audio into timestamped text. [Data](https://github.com/ToxaKZ/Sonatry.Data) stores audio and transcript revisions. You can transcribe without a database or search a saved meeting without loading a model.

**Desktop and server.** [NoteTaker](https://github.com/ToxaKZ/Sonatry.NoteTaker) embeds the .NET host in an Avalonia app. [Server](https://github.com/ToxaKZ/Sonatry.Server) runs the same host for connected clients. Both use the plugin catalog from [Sonatry.Plugins](https://github.com/ToxaKZ/Sonatry.Plugins). Give each running host its own archive.

**Embedding.** The [.NET](https://github.com/ToxaKZ/Sonatry.Net) and [Node.js](https://github.com/ToxaKZ/Sonatry.Node) SDKs load Core and Data independently. [Sonatry.Unity](https://github.com/ToxaKZ/Sonatry.Unity) runs Core in a local Rust process and returns text to the game. [Genesis](https://github.com/ToxaKZ/Sonatry.Genesis) turns that text into orders.

## Privacy and release status

- Audio and transcripts stay on your machine during the local examples. Configured remote text providers can receive transcript content and incur charges. Genesis can send complex commands to a configured provider.
- Keep credentials, recordings, exports and model weights outside the repositories. Avoid personal audio or tokens in issue reports. [Report a security issue privately](SECURITY.md).
- Source builds have been exercised on macOS ARM64. Hardware capture, long calls and other operating systems need separate validation. Third-party models, runtimes and datasets retain their own licenses.
