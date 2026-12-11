# <a id="DotNet_Interpreter_Helper"></a> Namespace DotNet.Interpreter.Helper

### Classes

 [AbstractInterpreter](DotNet.Interpreter.Helper.AbstractInterpreter.md)

Abstract class for machine control program interpretation.

 [CommandManager](DotNet.Interpreter.Helper.CommandManager.md)

Class responsible for managing interpreter commands.

 [MachineAxisIndexes](DotNet.Interpreter.Helper.MachineAxisIndexes.md)

Class containing machine axis indexes.
Provides mapping between axis name and its index in the control system.

 [RecordArray<T\>](DotNet.Interpreter.Helper.RecordArray\-1.md)

Helper class for working with a collection of records.
Provides search for an element index by string key.

 [Register](DotNet.Interpreter.Helper.Register.md)

Class representing a register.
Implements [INCT\_Register](STNCInterpreter.INCT_Register.md) and [INCT\_RegisterValues](STNCInterpreter.INCT_RegisterValues.md) interfaces.

 [RegisterManager](DotNet.Interpreter.Helper.RegisterManager.md)

Class responsible for working with a list of registers.
Implements the [INCT\_RegisterList](STNCInterpreter.INCT_RegisterList.md) interface.

 [RegisterValues](DotNet.Interpreter.Helper.RegisterValues.md)

Class for working with register values.
Implements the [INCT\_RegisterValues](STNCInterpreter.INCT_RegisterValues.md) interface.

 [Spindle](DotNet.Interpreter.Helper.Spindle.md)

Class for controlling the machine spindle.
Responsible for setting speed, direction, spindle operation mode and executing commands.

 [ToolLengthCompensation](DotNet.Interpreter.Helper.ToolLengthCompensation.md)

Class for tool length compensation.
Responsible for setting the length compensation mode, selecting the axis and performing compensation commands.

 [ToolRadiusCompensation](DotNet.Interpreter.Helper.ToolRadiusCompensation.md)

Class for tool radius compensation.
Responsible for setting the radius compensation mode and executing the compensation command.

### Structs

 [CurrentOperationAxisIndex](DotNet.Interpreter.Helper.CurrentOperationAxisIndex.md)

Structure representing the axis index of the current operation.

 [PersistentNullable<T\>](DotNet.Interpreter.Helper.PersistentNullable\-1.md)

Wrapper for nullable types that preserves the value even when HasValue is false.

 [Point3D](DotNet.Interpreter.Helper.Point3D.md)

Structure representing a point in 3D space with X, Y, and Z coordinates.
Provides an indexer for accessing coordinates by indices 1, 2, and 3.
Implements overloaded arithmetic operators and implicit conversions.

 [Point3DFlags](DotNet.Interpreter.Helper.Point3DFlags.md)

Structure for storing axis coordinate change flags.
Provides named access to flags for X, Y, and Z axes.

### Enums

 [FeedrateType](DotNet.Interpreter.Helper.FeedrateType.md)

Types of tool feedrate.

 [InterpolationType](DotNet.Interpreter.Helper.InterpolationType.md)

Types of interpolation for toolpath processing.

 [MotionType](DotNet.Interpreter.Helper.MotionType.md)

Types of tool motion.

### Delegates

 [ExecutionProcedureHandler](DotNet.Interpreter.Helper.ExecutionProcedureHandler.md)

Delegate for executing a procedure without parameters and return value.

 [RegisterCommandHandler](DotNet.Interpreter.Helper.RegisterCommandHandler.md)

Delegate for the executable register command.

 [RegisterManager.RegisterLinkAddedHandler](DotNet.Interpreter.Helper.RegisterManager.RegisterLinkAddedHandler.md)

Delegate for the event of adding a connection between a register index in the system and a register in the local list.

 [ValueValidationProcedureHandler](DotNet.Interpreter.Helper.ValueValidationProcedureHandler.md)

Delegate for validating a register value against specified conditions.

