# Administration

## Group policy

An administrator manages CAM Agent for every user through group policy. Policies are read from
the registry key `HKLM\SOFTWARE\Policies\Ency Software\CamAgent` and then from the same path under
`HKCU`; a value in `HKLM` wins. Removing a policy gives the users their own settings back.
Settings fixed by a policy are marked **Set by your organization**.

| Value | Type | Effect |
|---|---|---|
| `Enabled` | DWORD | `0` — CAM Agent does not start |
| `AllowedProviders` | list | The AI providers offered |
| `RouterBaseUrl` | address | The Router address, read-only for users |
| `AutoUpdate` | DWORD | Fixes automatic installation of updates on or off |
| `UpdateCheck` | DWORD | `0` — no update checks at all, no **Check for updates** |
| `Screenshots` | DWORD | Fixes **Don't take screenshots** (`0` — screenshots off) |
| `AllowedSpeechModes` | list | `local`, `server`, `deepgram`; an empty string turns voice input off |
| `SpeechServerUrl` | address | The speech server address, read-only for users |
| `BugReport` | DWORD | `0` — no **Report a bug** in the title bar menu |

Lists are comma-separated in `REG_SZ` or one item per line in `REG_MULTI_SZ`, case-insensitive. A
value that cannot be read is skipped; the rest applies.

- `CamAgent.exe --policy-template <folder>` writes the administrative templates `CamAgent.admx`
  with `en-US` and `ru-RU` language files for this build.
- `CamAgent.exe --policy-check` prints, as one JSON line, which policies apply, which do not and
  why, and which policies the version knows.

## Command-line options

- **`CamAgent.exe --install-mcp claude`** or **`codex`** registers the CAM tools in your own
  Claude Code or Codex for the CAM system selected in CAM Agent; the registration follows a later
  change of the CAM system. `--uninstall-mcp claude|codex` removes it.
- **`$key | CamAgent.exe --connect-router`** connects CAM Agent to the organization's router
  through the developer portal without opening the window. The key is read from standard input;
  CAM Agent must be closed.
