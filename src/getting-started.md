# Getting started

## Install

CAM Agent is installed in one of two ways. Both put the same copy on the computer: one copy
serves the store button, the setup program and the updates.

**From the Extension Store.** Open the Extension Store of the CAM system and install
**CAM Agent**. The package contains CAM Agent itself and a **CAM Agent** button among the
utilities of the CAM system. Restart the CAM system after installing: a running instance does
not pick up a newly installed extension.

**With the setup program.** Run **CamAgentSetup** from the CAM Agent download link. It installs
CAM Agent through the shared installer together with its required components: Claude Code (the
command-line tool through which CAM Agent talks to Claude and CAM GPT) and Git Bash. Optional
components are selected with check boxes:

- **Codex CLI**, **Qwen Code**, **Gemini CLI**, **Kimi Code** — command-line tools of the
  corresponding AI providers. A tool that was not installed is downloaded the first time you
  send a message to its provider.
- **Dictation on this computer** — speech recognition without sending audio anywhere
  (see [Settings](settings.md#speech)).
- **Element recognition by sight** — recognition of part features from the view of the open
  part, without a STEP file.

## First launch

1. **Start CAM Agent.** Press the **CAM Agent** button among the utilities of the CAM system.
   - If a CAM Agent window already works with this CAM system, the button brings it to the front.
   - If a CAM Agent window works with another running CAM system, the button says so: switch it
     with the program badge at the top of its window.
   - Otherwise the button starts the newest copy of CAM Agent on the computer, connected to the
     CAM system it was pressed from.
2. **Wait for the components.** A copy installed from the store downloads its required
   components, Claude Code and Git Bash, on the first start. The splash screen shows the
   progress. If the download fails, CAM Agent says what failed and offers to try again or to
   start without the component; it then tries again at the next start.
3. **Sign in.** The default provider is **CAM GPT**, which runs on your account: press
   **Sign in** when the chat asks for it, and sign in in the browser that opens. To use another
   provider, open the sign-in screen and choose it: **Continue with Claude**,
   **Continue with Codex** (a ChatGPT subscription), an API key, or **Router** — your organization's
   router. Keys are checked before they are saved and stored encrypted for your Windows account.
   See [AI providers and CAM GPT](providers.md).
4. **Check the program.** The program badge in the title bar names the CAM system the assistant
   works with. Click it to choose another running instance (each one shows its open project),
   another installed CAM system or **Other executable…**; **Start the CAM system** in the title
   bar menu starts it. The choice can be changed between the agent's answers. See
   [Programs](programs.md).
5. **Start working.** Type a request in the chat, press a card of the **Get started** panel, or
   run a slash command (see [Workflows and commands](workflows.md)).

## Requirements

- Windows 10 or 11, 64-bit
- A CAM system to work with projects. Without a program, CAM Agent works as a chat with the
  knowledge base.
- Some functions need a newer version of the CAM system: nesting, tool assembly, setup planning
  and building, extensions, element recognition by sight, reordering operations, the instance
  badge. On an older version the assistant says that the CAM system is too old for the function.

## Updates

- By default an update is downloaded quietly at startup and once a day, and installed at the
  next start or when you press **Update** in the title bar.
- **Check for updates** in the title bar menu checks at once. You can also ask the assistant to
  update itself: it checks the version and asks for confirmation first.
- Automatic updates are switched off with **Settings → General → Auto-update on startup**, or by
  the organization (see [Administration](administration.md)).
- On an older CAM system the store puts CAM Agent into its extensions folder. Such a copy does
  not update itself: **Update** installs the new version with the shared installer when it is on
  the computer, otherwise update the extension in the store.
