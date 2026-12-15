**English** | [Русский](README.md)

# TGVoiceMessagesEditText

A background console application for Windows that adds a text transcript to your voice messages in Telegram. It logs in to Telegram under your account, waits for a voice message you send, recognizes speech locally via Whisper, and writes the text into the message caption.

![Voice message with an automatic transcript in the caption](docs/images/example.png)

The recognized text appears under the voice message, so the other party can read it without listening to the recording.

## How it works

1. Logs in to Telegram as a user (MTProto, via [WTelegramClient](https://github.com/wiz0u/WTelegramClient)).
2. Receives updates about new messages and selects voice messages.
3. Immediately sets the caption to `Processing…` so it is clear that the message is being processed.
4. Downloads the audio and decodes Ogg/Opus to 16 kHz PCM ([Concentus](https://github.com/lostromb/concentus)).
5. Recognizes speech locally via [Whisper.net](https://github.com/sandrohanea/whisper.net) with the `ggml-large-v3-turbo` model, or sends the WAV to a configured HTTP API. If the API is unavailable, the application lazily switches to the local backend.
6. Replaces the `Processing…` caption with the transcript. If nothing could be recognized or an error occurred, the caption is removed.

### Which messages are processed

- Voice messages in private chats and in "Saved Messages".
- Only those sent by you.
- Not forwarded and without an existing caption.
- Not older than `MaxMessageAgeHours` (24 hours by default).
- Not sent to bots.

### Caption length

Telegram limits the caption to 1024 characters, or 2048 for Premium accounts. The limit is determined at login. A longer transcript is truncated and ends with the `…` character.

## Requirements

- Windows x64.
- .NET 9 SDK to build from source. The published exe is self-contained.
- Telegram `api_id` and `api_hash` from [my.telegram.org](https://my.telegram.org) → API development tools.
- About 1.6 GB of disk space for the Whisper model, which is downloaded on first launch.
- Optional: a graphics card. Vulkan works on most GPUs, CUDA 12 on NVIDIA.

## Build

```powershell
.\src\TGVoiceMessagesEditText\build-single-exe.ps1 -OutputDir "D:\dist\TGVoiceMessagesEditText"
```

The script publishes a self-contained single-file exe and copies it to `OutputDir`. The `-Launch` parameter starts the application after the build.

When redeploying, `OutputDir` is cleaned except for `settings.json`, `data`, `models` and `cuda`, so account login, settings and downloaded files are preserved.

Running tests:

```powershell
dotnet test
```

## First launch

1. Run `TGVoiceMessagesEditText.exe`.
2. Enter `api_id` and `api_hash`. They are saved to `settings.json`.
3. Enter the phone number, the confirmation code and, if enabled, the two-step authentication password.
4. Wait for the model to download. Progress is printed to the console.

After that, the application keeps running and captions new voice messages. You can stop it with `Ctrl+C`.

The application is portable: all files are located next to the exe.

| Path | Purpose |
| --- | --- |
| `settings.json` | Settings |
| `data/` | Telegram session and update state |
| `models/` | Whisper model |
| `cuda/` | CUDA libraries, downloaded when the CUDA backend is used |
| `test-recordings/` | Saved voice messages, in test mode only |

If the folder is read-only, the Telegram session is kept in memory and you will have to log in on every launch.

## Settings

`settings.json` is created next to the exe.

| Key | Default | Description |
| --- | --- | --- |
| `Telegram.ApiId` | `0` | Telegram API id |
| `Telegram.ApiHash` | empty | Telegram API hash |
| `Telegram.PhoneNumber` | empty | Phone number in international format. If empty, it is requested interactively |
| `Telegram.MaxMessageAgeHours` | `24` | Messages older than this are ignored |
| `Speech.Backend` | `Vulkan` | `Vulkan`, `Cuda`, `Cpu` or `Api` |
| `Speech.GpuName` | `GTX 1660` | Name of the preferred graphics card. If it is not found, the CPU is used |
| `Speech.CpuThreads` | `0` | Number of CPU threads. `0` — all cores |
| `Speech.Language` | `ru` | Recognition language code |
| `Speech.ModelPath` | empty | Path to a custom ggml model. If empty, `models/ggml-large-v3-turbo.bin` is used |
| `Speech.Api` | empty | HTTP API settings, used only with `Speech.Backend: Api` |
| `TestMode` | `false` | Saves every processed voice message as `.ogg` and `.wav` in `test-recordings/` |

Set your own graphics card in `Speech.GpuName`: the default value is the author's card.

For WhisperAPIHandler, add the following to `settings.json`:

```json
{
  "Speech": {
    "Backend": "Api",
    "Api": {
      "Endpoint": "http://127.0.0.1:5080/api/transcriptions",
      "RequestMethod": "POST",
      "HealthEndpoint": "http://127.0.0.1:5080/health",
      "HealthMethod": "GET",
      "HealthResponseProperty": "status",
      "HealthResponseValue": "ready",
      "AudioContentType": "audio/wav",
      "LanguageParameter": "language",
      "Language": "auto",
      "TextResponseProperty": "text",
      "LanguageResponseProperty": "language",
      "DurationResponseProperty": "durationSeconds",
      "BackendResponseProperty": "backend",
      "TimeoutSeconds": 0,
      "Headers": {}
    }
  }
}
```

`TimeoutSeconds: 0` disables the timeout. An empty `HealthEndpoint` disables the readiness check, and an empty `LanguageParameter` does not add a language parameter.

## Notes

- The application runs as a user account, not a bot. Keep `settings.json` and `data/` secret: they grant access to your Telegram account.
- Recognition quality depends on the selected language. Set `Speech.Language` to the language you speak.
