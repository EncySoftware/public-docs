# Setup sheets, tools and setups

The assistant prepares the machine and the tools of a project from a setup sheet, plans how the
part is clamped and builds the setups in the project. These functions need a newer version of the
CAM system — see [Requirements](getting-started.md#requirements).

## Tools from a setup sheet

Attach a setup sheet or a tool list to a message (PDF, workbook, CSV, text or a photo) and ask to
prepare the tools.

1. **Machine check.** The assistant checks that the project's machine takes tool assemblies and
   names every spindle, turret position or head without a connection type. It offers what it can
   set itself — the advanced tools mode, a connection such as BT40 — and sets it once you agree.
2. **Questions.** The assistant asks at most one batch of questions.
3. **Catalog search.** Each tool is looked up in the cutting tool catalog: the exact part by its
   code and maker, otherwise a tool of the same kind and size, otherwise a generic drill or end
   mill. A tool of another kind never replaces the one asked for; every substitution is named
   with its reason.
4. **Assembly.** Each tool is assembled up to the spindle of the project's machine: a collet or
   chuck and an arbor from the same catalog, or the holder the sheet names. A holder of another
   standard in the sheet is reported, never used.
5. **Into the project.** The assembled tools go into the project with the T numbers and stickouts
   of the sheet: the tool kit goes into the libraries of the CAM system, and each assembly into
   its magazine position. When you are signed in to your account, the kit is also saved to a
   library of your account on the catalog site.
6. **Report.** Every position is reported with what was found, substituted or taken by default.

**Mill-turn machines.** The turret position or head magazine slot of each tool and the spindle
it works in are read from the sheet. Each tool of a turret position gets a block: the one the
sheet names or one that suits the kind of tool, in the sub-spindle variant for a sub-spindle
tool. Two tools on one position, a position the turret does not have, a milling tool on a static
block or a turning tool on a driven block is asked about.

**Checking the machine against a sheet.** In the tool assembly mode the assistant reads the
assemblies on the machine — T number, correctors, magazine position, spindle, overhang or the
position of a turning tool in its block, and the parts of each assembly — and compares the tool
length from the spindle with the setup sheet.

## Operation tool assemblies

The assistant reads and changes an operation's tool assembly the way it is done on the **Tool**
tab of the operation: finds an assembly in the library with search and filters, replaces the tool
or an adapter, picks the adapter socket, the correctors and the magazine position, and edits
component sizes.

## Setup planning

- **Vise setup on a 3-axis machine.** The assistant plans the setup the way a machinist would:
  which side goes up and which along the jaws, a standard stock with allowances, the vise
  opening, parallels and grip, the height above the jaws, G54 and what stays for the second
  setup. Each number comes with how it was reached; inch parts are planned in inches.
- **Indexed 3+2 setup on a 5-axis machine.** The directions the part is machined from, the side
  to clamp so that the fewest setups reach them all, the stock with room for the grip, and the
  setups with a coordinate system and the machine's axis angles for each direction.
- **Machine and part analysis.** The assistant reads the axes of the project's machine and their
  limits, checks whether the machine reaches a direction of the part, and finds the holes,
  pockets, slots, steps and inclined faces of the part with their directions, depths and
  diameters.

## Building setups

The assistant builds the planned setup in the project: turns and moves the part on the table,
makes the stock — a box, bar, tube, a body of revolution of the part or a prism — takes a vise
from the fixtures library, puts the stock between the jaws, adds and names setups, and gives a
coordinate system its work offset G54…G59. Each result is read back from the CAM system.
