# FAQ

**Something went wrong.**
Click **Report a bug** in the title bar menu, describe the problem and press **Send**. The report
goes with the CAM Agent logs to the support of your CAM system, and the window shows the request
number; the answer comes to the e-mail of your CAM account. What is removed from the logs before
sending is listed in [Privacy](privacy.md). If the report cannot be sent, the logs are saved on the
desktop: attach them to a request to support. **Show logs** opens their folder.

**Where are the logs?**
`%LOCALAPPDATA%\CamAgent3\Logs\` — the log of the current session; finished sessions are kept in
the `archive` folder (the last 10). **Logs** in the title bar menu opens the folder.

**How do I update?**
See [Updates](getting-started.md#updates).

**How do I switch the provider or model?**
Use the provider and model selector in the toolbar. To sign in to another provider, use
**Switch Account** in the title bar menu or **Settings → Connection to the model → Change**. See
[AI providers and CAM GPT](providers.md).

<a id="cam-gpt-account"></a>
**CAM GPT says it needs your account, or that it couldn't identify the CAM user.**
CAM GPT runs on your account, and CAM Agent signs in to it itself:

1. Press **Sign in** under the message, or in the window of the CAM GPT badge at the bottom
   of CAM Agent. The browser opens the sign-in page.
2. Sign in there. If the browser is signed in to the account already, no password is asked.
   If you forgot the password, use **Forgot Password?** on that page.
3. Go back to CAM Agent. The message that was stopped goes out by itself.

The window of the CAM GPT badge shows the account CAM Agent is signed in with, and **Sign out**
beside it. The sign-in does not depend on the CAM system: it works when the CAM system is
signed in with the hardware protection key or is not running.

Versions of CAM Agent without the **Sign in** button take the account from the CAM system:
open its home page and sign in through the browser, so that your name and email show at its
bottom left. A sign-in with the hardware protection key does not give CAM Agent the account.

**The CAM GPT limit is used up.**
The free weekly limit resets every Monday; the CAM GPT badge shows when. Until then, connect your
own Claude or ChatGPT subscription, use another provider or, where offered, buy credits. See
[AI providers and CAM GPT](providers.md#cam-gpt).

**Can I use CAM Agent without the CAM system?**
Yes. Without a program CAM Agent answers from the knowledge base: the documentation, machine
manuals, cloud projects and the cutting tool catalog. See [Programs](programs.md).

**How do I stop the assistant from taking screenshots?**
Turn on **Settings → Privacy → Don't take screenshots**.

**How do I change the language?**
The window language is set in **Settings → General → Language** and takes effect after a restart.
The assistant answers in the language of your latest message.

**How do I reset the chat?**
Type `/clear`, or start a new session in the **Sessions** panel.

**How do I recognize part features?**
Type `/feature` or press the **Feature recognition** card. The viewer opens a STEP file or takes
the geometry of the open project.

**How do I machine a part automatically?**
Type `/yolo` — from model to NC program with minimal interaction. For a step-by-step guided
workflow, type `/wizard`.

**Can the assistant reorder or delete an operation?**
Yes — ask it to move an operation after another one, make it the first, or delete it. Before
deleting, the assistant names the operation and waits for your confirmation: a deletion cannot
be undone from the chat, and once the project is saved the only way back is building the
operation again. Reordering does not recalculate toolpaths — ask for a recalculation when the
new order changes what a later operation machines. Reordering needs a newer version of the CAM
system — see [Requirements](getting-started.md#requirements).

**Can I use the CAM tools from my own Claude Code or Codex?**
Yes: run `CamAgent.exe --install-mcp claude` or `CamAgent.exe --install-mcp codex`. See
[Administration](administration.md#command-line-options).
