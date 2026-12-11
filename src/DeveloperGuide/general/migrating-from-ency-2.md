# Moving an application from ENCY 2 to ENCY 3

What an extension or an external application built against ENCY 2 has to change to build and run with ENCY 3. A project saved by ENCY 2 opens in ENCY 3 with its machine, operations and calculated toolpaths; this page is about code only.

## .NET 10

The interop assemblies of ENCY 3 target .NET 10: they reference `System.Runtime 10.0.0.0`. A project that targets an earlier .NET fails to compile against them with `CS1705`, and a .NET 8 process cannot load them.

- Set `<TargetFramework>net10.0-windows</TargetFramework>` in extensions, external applications and macro projects.
- Build with the .NET 10 SDK. ENCY installs the .NET 10 runtime, not the SDK.

## Installation folder

ENCY 3 is installed into its own folder, next to ENCY 2. An external application that loads `CAMIPC.Helper.Cam.dll` from the installation takes it from the `Bin64` of the product it drives, for example `C:\Program Files\ENCY Software\ENCY 3\Bin64` — see [IPC connection](../ipc/connection.md).

## Changed members

Each change below stops ENCY 2 code from compiling; the compiler error points at the call.

| ENCY 2 | ENCY 3 |
|---|---|
| `ICamIpcTechOperation.XmlProp` | `ICamIpcTechOperation.XMLProp` — the case of the name changed, the property is the same |
| `ICadIpcSketch.AddLine(x1, y1, x2, y2, ctx)` | `AddLine(x1, y1, x2, y2, id, ctx) → ICadIpcLine*` |
| `ICadIpcSketch.AddArc(x1, y1, x2, y2, cx, cy, r, ctx)` | `AddArc(x1, y1, x2, y2, cx, cy, r, clockwise, id, ctx) → ICadIpcArc*` |
| `ICadIpcSketch.AddCircle(cx, cy, r, ctx)` | `AddCircle(cx, cy, r, id, ctx) → ICadIpcArc*` |
| `ICadIpcSketch.AddPoint(x, y, ctx)` | `AddPoint(x, y, id, ctx) → ICadIpcPoint*` |
| `IIpcLogger` in `CAMIPC.Helper`; `IIpcInteraction.Logger` typed `IExtensionLogger*` | `IIpcLogger` in `CAMIPC.IpcInteraction`; `IIpcInteraction.Logger` typed `IIpcLogger*` — see [IIpcLogger](../ipc/application.md#iipclogger) |

The sketch methods now return a snapshot of the created entity. `id` is a string of your choice that identifies the returned object; pass an empty string when you do not need it. `AddArc` also gained `clockwise`, the direction of the arc. `AddRectangle`, `AddSlot` and `AddPolygon` did not change. See [CAD over IPC](../ipc/cad.md).

## New calls for old workarounds

These do not break ENCY 2 code, but replace what it had to work around:

| Task | ENCY 3 |
|---|---|
| Find the node of an imported file | `ImportFileAsNode` returns it; `ImportFile` is deprecated — see [Geometry over IPC](../ipc/geometry.md#11-icamipcgeometryimporter) |
| Know whether NC generation succeeded and what the postprocessor said | `SaveCLDataInfo` + `GenerateNC` — see [NC generation over IPC](../ipc/nc-simulation.md#generatenc-over-ipc) |
| Create a project from an external application, also in a console instance | `ICamIpcApplication.CreateNewProject`, then set the machine explicitly — see [Application over IPC](../ipc/application.md#icamipcapplication) |
| Know when `MainForm` can be read | `ICamIpcApplication.IsMainFormReady` |
| Get the error of an asynchronous command | `ICamIpcApplication.WaitForAsyncWork` |
| Bring a new tool into the project without a library | `SaveToolItemToFile` of the Machining Tools Import API + `ImportToolsFromFile` — see [Tools over IPC](../ipc/tools-machine.md#creating-tools-from-an-external-application) |
| Run the redundant axes optimizer of a robot operation | `GetRedundantAxesOptimizer` — see [Project over IPC](../ipc/project.md#redundant-axes-optimizer) |
