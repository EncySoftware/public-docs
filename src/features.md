# Features

Functions marked with an asterisk (\*) need a newer version of the CAM system — see
[Requirements](getting-started.md#requirements).

## Working in the CAM system

- **CAM tools.** Project and calculation, operations (create, reorder\*, delete, recalculate one
  operation, edit parameters including array elements), geometry, tools and tool assemblies\*,
  machine, coordinate systems, simulation, NC code. Full list — [Agent tools](mcp-tools.md).
- **Setup sheets, tool assembly and setups\*.** Preparing the tools of a setup sheet from the
  cutting tool catalog, checking the machine against a sheet, planning and building vise and
  3+2 setups — see [Setup sheets, tools and setups](setup-and-tools.md).
- **Stock.** A box, a bar, a tube, a body of revolution of the part or a prism.
- **Nesting\*.** The assistant nests parts on sheets without opening the nesting window, or works
  the open nesting window the way you do, and reports the result sheet by sheet and part by part.
- **NC programs and postprocessors.** NC program generation, loading an NC program file into an
  NC program operation with its interpreter, building a .NET postprocessor after a code change
  with the compiler errors shown.
- **Extensions\*.** The assistant writes an extension of the CAM system from its API reference
  and example extensions, has the CAM system build it, adds it to the utilities and runs it
  without a restart. An extension can also run from the right-click menu of an operation, at
  startup or on NC export.
- **CAD parts.** The assistant builds a part from a drawing or from given dimensions as a CAD
  model in the open project, and changes it later by the name it has in the Model tree.
- **CAM notifications.** The assistant reads what the CAM system shows under its notification
  bell; notifications also come with the results of calculation, NC generation and import.
- **3D scene analysis.** The assistant takes viewport screenshots from different angles, checks
  geometry, toolpaths and simulation results. **Don't take screenshots** turns this off
  (see [Settings](settings.md#privacy)).

## Analysis

- **Feature recognition.** A built-in 3D viewer: open or drag a STEP file, or press
  **Refresh from CAM** to take the geometry of the open project. The backend is chosen in the
  viewer:
  - **BRepFormal (48 classes)** — the default: geometric rules classify the faces of the model
    into 48 feature classes on the recognition server.
  - **Smart Override (48, hybrid)** — the same 48 classes, recognized by a neural network
    together with the geometric rules.
  - **CAM built-in (from open project)** — the CAM system's own feature recognizer on the open
    project. It gives exact parameters (diameter, depth, thread, chamfer angle); while it runs,
    the CAM system does not respond.

  A table lists each feature with **Type**, **Caption**, **Size** and **State**; clicking a row
  or a legend type highlights it in the CAM viewport. **Accept results** passes them to the
  agent, with an optional comment.
- **Element recognition by sight\*.** With the optional component installed, the assistant
  recognizes features from the view of the open part, without a STEP file.
- **Machining time and cost.** The real operation times from the CAM system, cycle time and cost
  estimation; the assistant asks for the machine rate.
- **MRR / tool life.** Productivity against tool life.
- **STL analysis.** Geometric metrics and mesh quality checks.
- **Machining result comparison.** The simulation result against the target model: residual
  volume, maximum and average stock, gouges, surface coverage.

## Knowledge

- **Documentation search.** The agent searches the documentation of the CAM system by the
  meaning of a query through an online search service. CAM Agent keeps no copy of the
  documentation: without the service the assistant says that search is unavailable.
- **Knowledge bases.** Tuner, the postprocessor editor, G-code interpreters for simulation, the
  API of the CAM system and its example extensions.
- **Machine manuals.** The programming manuals of CNC controls and robots (Fanuc, Haas,
  SINUMERIK, Heidenhain, Mazak, Okuma, Mitsubishi, ABB, KUKA, Yaskawa, Universal Robots, Stäubli,
  Kawasaki), with the manual's own figures and tables in the reply. Manuals need your account and
  have a daily allowance of pages.
- **Cloud projects.** The team's cloud projects can be listed and read — machine, tools,
  operations — and compared with the open project. Read only.
- **AI skills.** Built-in skills come from the server and are applied when a task matches.
  `/skill` adds your own skill from a `.md` or `.txt` file; `/skills` lists the skills and removes
  your own. Your skills stay on this computer.
- **Notes and project catalog.** The assistant keeps notes from past work on this computer — what
  fixed a problem, how you prefer things done — and a catalog of the projects it worked on, so
  you can ask about earlier work. This works with every provider.

## Chat

- **Providers.** CAM GPT (default), Claude, Router (your organization's router), OpenAI (Codex), Qwen,
  DeepSeek, Gemini, Kimi — see [AI providers and CAM GPT](providers.md).
- **Work modes.** **Agent** or **Plan** in the chat mode menu, and the **Thinking** switch.
- **Effort.** **Low**, **Medium**, **High**, **Extra**, **Max**; remembered per model.
- **Approvals.** Tools that only read run at once. A tool that changes the project, files or the
  machine shows a card: **Approve**, **Deny**, or an "always" choice — for this tool, or for all
  the tools of its group (for example, all CAM tools), in this project or globally.
  **Auto-approve tool calls** in Settings removes the cards. A call that moves a real robot always
  asks.
- **Attachments.** Images (screen region capture, paste with Ctrl+V, files, drag and drop), and
  PDF, XLSX/XLSM, CSV/TSV, TXT and MD files: their text reaches the assistant with every
  provider. **Observe screen** records screenshots together with your voice.
- **Voice input.** On this computer, through your own speech server or through Deepgram — see
  [Settings](settings.md#speech).
- **Sessions.** The **Sessions** panel (the button in the title bar, or **Sessions** in the title
  bar menu) lists conversations grouped by date: search, pin, rename,
  delete, start a new one. A reopened conversation shows its tool steps and notices in the
  original order.
- **Context.** The tooltip of the [title bar menu](#title-bar-menu) button shows the model and how full its context
  window is; long conversations are compressed automatically. **Retry** resends a failed request; **Continue**
  appears when the model stops without an answer.
- **Interactive tutorial.** Step-by-step onboarding via `/tutorial`.
- **Language and theme.** The window in English or Russian; the assistant answers in the language
  of your latest message. Light, dark or automatic theme.

## Title bar menu

The menu button in the title bar; its tooltip shows the model and how full its context window is.

- **Program items** — depend on the selected program: **Start the CAM system**,
  **Choose a program…**, and for the robot programming system **Start … with the API on** or
  **Restart … with the API on** (see [Programs](programs.md)).
- **Switch Account** — the sign-in screen of the providers (see [AI providers and CAM GPT](providers.md)).
- **Logs** — the folder of the CAM Agent logs.
- **Report a bug** — a report to support with the logs (see [FAQ](faq.md)).
- **Changelog** — what changed in the versions of CAM Agent.
- **Check for updates** — checks at once (see [Updates](getting-started.md#updates)).
- **Sessions** — the **Sessions** panel.
- **Settings** — see [Settings](settings.md).
- **Open bin folder** — the service folder of the CAM Agent components; for support when
  investigating a problem.
- **Help** — this documentation in the browser.

The organization can remove **Report a bug** and **Check for updates**
(see [Administration](administration.md)).
