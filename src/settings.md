# Settings

**Settings** is opened from the title bar menu. Changes are stored with **Save settings**;
**Open folder** opens the folder of the settings file. A setting fixed by the organization is
marked **Set by your organization** and cannot be changed (see [Administration](administration.md)).

## Connection to the model

**In use** names the current provider. **Change** saves the settings and opens the sign-in
screen, where the provider is switched. **Other providers** shows the API keys of the other
providers. The **Router** block is described in
[AI providers and CAM GPT](providers.md#router).

## Privacy

**Don't take screenshots.** Neither the assistant nor CAM Agent captures the CAM viewport or your
screen: the screenshot tool is switched off, `/scan` sends no views and screen observation is
unavailable. Images you attach yourself are still sent. Takes effect from the next message.

## Speech

**Recognition.** Where voice input is recognized:

- **On this computer** — Whisper on this computer; speech never leaves it. The speech recognizer
  is downloaded once with **Download** (or installed with the setup program). **Check** recognizes
  a recorded phrase and shows how fast it went; a graphics card makes it fast. **Remove** deletes
  the recognizer.
- **Your server** — a server with the OpenAI-compatible speech recognition API
  (`/v1/audio/transcriptions`). Fields **Address**, **Key** (only if the server asks for one) and
  **Model** (empty sends `whisper-1`); **Check** sends a recorded phrase to the address.
- **Deepgram (cloud)** — speech goes to Deepgram with your **Deepgram key**, recognized in real
  time.

**Dictation language.** The language of voice input; it is also switched from the toolbar.

**Microphone.** The input device.

## General

- **Permission timeout (seconds).** How long an approval card waits for an answer.
- **Auto-approve tool calls.** Tool calls run without approval cards. Calls that move a real robot
  still ask.
- **Auto-update on startup.** Downloads updates by itself — see
  [Updates](getting-started.md#updates).
- **Terse replies.** Short, telegraphic answers instead of full prose; saves tokens and the
  CAM GPT limit. Tool arguments, numbers, code and warnings about irreversible actions stay exact.
- **Theme.** **Auto (follow CAM)**, **Light** or **Dark**. Also changed with `/theme`.
- **Language.** The language of the window: English or Russian; **Default** keeps the language of
  your edition. Takes effect after a restart, which CAM Agent offers. The assistant answers in the
  language of your latest message, whatever the window language.

## Program

The section of the selected program. For a CAM system:

- **CAM path.** The full path to the CAM system executable.
- **Don't restart CAM unless idle (seconds).** The assistant may restart the CAM system to recover
  when it hangs. It does so only when you ask for it or when nobody has worked in the CAM system for
  at least this many seconds; after a crash of the CAM kernel it restarts the CAM system at once.
- **Skip LLM for direct commands.** Exact phrases such as "save the project" or "show status" are
  run directly, without the model; saves tokens on trivial commands.

## Advanced

Collapsed by default.

- **Git Bash path.** The full path to `bash.exe` the assistant uses.
- **Skill folder (for skill authors).** A folder of `.md` files used as an additional skill
  source, for writing and debugging skills without publishing them. Changes apply from the next
  message; empty turns it off.
