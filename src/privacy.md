# Privacy

- **No usage statistics.** CAM Agent sends no usage statistics.
- **No telemetry of the provider tools.** CAM Agent switches off the usage statistics and
  telemetry of the command-line tools it runs — Claude Code, Codex, Gemini CLI, Qwen Code and
  Kimi Code — in their settings and environment.
- **What goes to the provider.** Your messages, attached files and images, the screenshots the
  assistant takes and the results of the tools go to the selected AI provider.
- **Screenshots.** **Settings → Privacy → Don't take screenshots** stops every capture of the CAM
  viewport and the screen (see [Settings](settings.md#privacy)).
- **Voice.** With **On this computer** speech never leaves the computer; **Your server** sends it
  to your server only. Deepgram is asked not to train on your audio.
- **Keys and sign-in.** API keys, the router key and the account sign-in are stored on this
  computer, encrypted for your Windows account.
- **Your skills and notes.** Skills you add with `/skill` and the notes the assistant keeps from
  past work stay on this computer; nothing is sent anywhere.
- **Logs and bug reports.** In the CAM Agent logs, e-mail addresses are replaced with `<email>`,
  your Windows user folder in paths with `<user>`, tokens with `<token>` and API keys with `<key>`.
  **Report a bug** sends your description and these logs to the support of the CAM system; the
  most detailed (trace) entries are left out of the report.
