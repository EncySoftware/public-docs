# Programs

A CAM Agent window works with one program at a time. The program badge in the title bar names it
and shows its state: **(not running)**, **(hung)**, **(not found)**. Click the badge to switch:

- **Running** — running instances of the program, each with its open project. With several
  instances running, the badge names the one in use, and the instance shows a badge with the
  assistant's name in its header (see [Requirements](getting-started.md#requirements)).
- **Installed** — other installed programs.
- **Other executable…** — any other executable of a CAM system.

**Start the CAM system** in the title bar menu starts the selected CAM system.

The program can be switched once the current answer is finished; the next message goes to the
new instance. A program that starts CAM Agent itself, such as the store button, opens a window
that works with that program.

## CAM system

The full set of features: the CAM tools, workflows, quick actions, feature recognition, the
project commands. The agent's tools work with the instance selected in the badge; a few of them
need a newer version of the CAM system (see [Requirements](getting-started.md#requirements)).

## Robot programming system

CAM Agent works with a robot programming system through the program's own API.

- The badge shows whether the API answers: **(API off)**, **(API key refused)**. Its menu offers
  **Start … with the API on** or **Restart … with the API on**.
- The API key is set in the external API settings of the robot programming system; it may
  contain Latin letters and digits only.
- Every call that moves a real robot asks for your approval, whatever the auto-approve settings
  say.
- Workflows and quick actions are not available; questions about the program are answered from
  its documentation.

## Tuner

CAM Agent answers questions about Tuner from its knowledge base — its help, its windows, known
problems — without Tuner running. It cannot act in Tuner. CAM GPT signs in with the Tuner's
account. Tuner is opened by its own button or with **Other executable…**.

## No program

Without a program the window has no badge, workflows or CAM tools. The assistant answers from the
knowledge base: the documentation, the programming manuals of CNC controls and robots, the team's
cloud projects and the cutting tool catalog. **Choose a program…** in the title bar menu connects
a program.
