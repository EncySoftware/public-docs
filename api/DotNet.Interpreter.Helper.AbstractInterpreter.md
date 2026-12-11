# <a id="DotNet_Interpreter_Helper_AbstractInterpreter"></a> Class AbstractInterpreter

Namespace: [DotNet.Interpreter.Helper](DotNet.Interpreter.Helper.md)  
Assembly: DotNet.Interpreter.Helper.dll  

Abstract class for machine control program interpretation.

```csharp
public abstract class AbstractInterpreter : INCT_Interpreter
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[AbstractInterpreter](DotNet.Interpreter.Helper.AbstractInterpreter.md)

#### Implements

[INCT\_Interpreter](STNCInterpreter.INCT_Interpreter.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter__ctor"></a> AbstractInterpreter\(\)

Initializes a new instance of the [AbstractInterpreter](DotNet.Interpreter.Helper.AbstractInterpreter.md) class.

```csharp
public AbstractInterpreter()
```

## Fields

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter__commands"></a> \_commands

Command manager used by the interpreter to manage program commands.

```csharp
protected CommandManager _commands
```

#### Field Value

 [CommandManager](DotNet.Interpreter.Helper.CommandManager.md)

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter__isEndOfProgram"></a> \_isEndOfProgram

Flag indicating whether program interpretation has been completed.

```csharp
protected bool _isEndOfProgram
```

#### Field Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter__registers"></a> \_registers

Register manager used by the interpreter to manage registers.

```csharp
protected RegisterManager _registers
```

#### Field Value

 [RegisterManager](DotNet.Interpreter.Helper.RegisterManager.md)

## Properties

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_Analyzer"></a> Analyzer

Returns the analyzer object for the control program.

```csharp
public INCT_Analyzer2 Analyzer { get; }
```

#### Property Value

 [INCT\_Analyzer2](STNCAnalyzer.INCT_Analyzer2.md)

#### Remarks

Provides access to control program text analysis settings.

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_AxesBrakes"></a> AxesBrakes

Returns the AutoAxesBrakes interface for controlling automatic axis brake output commands.

```csharp
public INCT_CLData_AutoAxesBrakes AxesBrakes { get; }
```

#### Property Value

 [INCT\_CLData\_AutoAxesBrakes](STNCInterpreter.INCT_CLData_AutoAxesBrakes.md)

#### Remarks

Used when there is no need to output information about enabling or disabling axis brakes to CLData.

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_BEA"></a> BEA

Returns the execution array object for control program blocks.

```csharp
public INCT_BlockExecArray BEA { get; }
```

#### Property Value

 [INCT\_BlockExecArray](STNCInterpreter.INCT_BlockExecArray.md)

#### Remarks

Provides access to the list of objects in the current block for interpretation.

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_CLD"></a> CLD

Returns the CLData interface (Cutter Location Data) for interacting with toolpath data

```csharp
public INCT_CLData2 CLD { get; }
```

#### Property Value

 [INCT\_CLData2](STNCInterpreter.INCT_CLData2.md)

#### Remarks

Provides access to toolpath generation functionality, allowing creation and manipulation of cutter location data for machining operations. Uses machine-based CLData rather than geometric CLData for toolpath formation.

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_Commands"></a> Commands

Returns the command manager used by the interpreter to manage program commands.

```csharp
public CommandManager Commands { get; }
```

#### Property Value

 [CommandManager](DotNet.Interpreter.Helper.CommandManager.md)

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_Comment"></a> Comment

Returns the Comment interface for handling program comments and annotations.

```csharp
public INCT_CLData_Comment Comment { get; }
```

#### Property Value

 [INCT\_CLData\_Comment](STNCInterpreter.INCT_CLData_Comment.md)

#### Remarks

Enables adding explanations to individual commands or groups of commands. Provides functionality for including service information for technologists or machine operators.

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_Connect"></a> Connect

Returns the Connect interface for accessing secured data from protected files.

```csharp
public INCT_Connect Connect { get; }
```

#### Property Value

 [INCT\_Connect](STNCConnect.INCT_Connect.md)

#### Remarks

Required for licensed secure interpreter containers.

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_CurrentLine"></a> CurrentLine

Gets or sets the current processed block (line) of the machine control program.

```csharp
public string CurrentLine { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_CutTo5d"></a> CutTo5d

Returns the CutTo5d interface for generating tool paths along normal vectors.

```csharp
public INCT_CLData_CutTo5d CutTo5d { get; }
```

#### Property Value

 [INCT\_CLData\_CutTo5d](STNCInterpreter.INCT_CLData_CutTo5d.md)

#### Remarks

Enables creation of 5-axis toolpaths by generating movements along surface normal vectors, facilitating advanced machining operations on complex geometries.

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_EQ"></a> EQ

Returns the equipment object of the machine.

```csharp
public INCT_Equipment2 EQ { get; }
```

#### Property Value

 [INCT\_Equipment2](STNCInterpreter.INCT_Equipment2.md)

#### Remarks

Provides access to various machine equipment parameters.

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_GCLD"></a> GCLD

Returns the GeomCLData interface for generating tool path movements using geometric axes.

```csharp
public INCT_GeomCLData GCLD { get; }
```

#### Property Value

 [INCT\_GeomCLData](STNCInterpreter.INCT_GeomCLData.md)

#### Remarks

Provides functionality for creating toolpath movements using geometric coordinate system axes.

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_Kernel"></a> Kernel

Returns the system kernel interface.

```csharp
public INCT_Kernel2 Kernel { get; }
```

#### Property Value

 [INCT\_Kernel2](STNCInterpreter.INCT_Kernel2.md)

#### Remarks

Provides functionality for working with control program text, subprograms, 
            logging messages to the CAM system protocol, displaying popup notifications, 
            and restarting the interpreter in contour extraction mode.

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_OriginShiftRotate"></a> OriginShiftRotate

Returns the AddOriginByShiftAndRotate interface for coordinate system shifting and rotation according to specified parameters.

```csharp
public INCT_AddOriginByShiftAndRotate OriginShiftRotate { get; }
```

#### Property Value

 [INCT\_AddOriginByShiftAndRotate](STNCInterpreter.INCT_AddOriginByShiftAndRotate.md)

#### Remarks

Enables precise manipulation of the coordinate system through translation and rotation operations based on user-defined parameters.

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_ParentInterpreter"></a> ParentInterpreter

Returns the parent interpreter interface.

```csharp
public INCT_Interpreter ParentInterpreter { get; }
```

#### Property Value

 [INCT\_Interpreter](STNCInterpreter.INCT_Interpreter.md)

#### Remarks

Provides access to the parent interpreter's functionality, enabling hierarchical interpretation and allowing this interpreter to utilize capabilities of the parent interpreter when needed.

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_PocketCycleFormer"></a> PocketCycleFormer

Returns the PocketCycleFormer interface for simplifying the generation of movements for circular pocket milling cycles.

```csharp
public INCT_CLData_PocketCycleFormer PocketCycleFormer { get; }
```

#### Property Value

 [INCT\_CLData\_PocketCycleFormer](STNCInterpreter.INCT_CLData_PocketCycleFormer.md)

#### Remarks

Provides functionality for automating toolpath generation in pocket milling operations, reducing the complexity of programming circular pocket machining sequences.

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_SS"></a> SS

Returns the system state object of the machine.

```csharp
public INCT_SysState2 SS { get; }
```

#### Property Value

 [INCT\_SysState2](STNCInterpreter.INCT_SysState2.md)

#### Remarks

Provides access to the formed register list (taking into account the settings file, program library, and parent interpreters).

## Methods

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_AfterInterprete"></a> AfterInterprete\(\)

Method that performs actions after interpreting each block.

```csharp
public virtual void AfterInterprete()
```

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_BeforeInterprete"></a> BeforeInterprete\(\)

Method that performs actions before starting the interpretation of each block.

```csharp
public abstract void BeforeInterprete()
```

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_CanExecuteParameterCommand_System_IntPtr_"></a> CanExecuteParameterCommand\(nint\)

Checks if a command with the specified parameter can be executed.

```csharp
protected virtual bool CanExecuteParameterCommand(nint executionParameter)
```

#### Parameters

`executionParameter` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

Pointer to the command parameter.

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<code>True</code> if the command can be executed, otherwise <code>false</code>.

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_CanExecuteRegisterCommand_STNCInterpreter_INCT_BaseReg_"></a> CanExecuteRegisterCommand\(INCT\_BaseReg\)

Checks if a command can be executed for the specified register.

```csharp
protected virtual bool CanExecuteRegisterCommand(INCT_BaseReg baseRegister)
```

#### Parameters

`baseRegister` [INCT\_BaseReg](STNCInterpreter.INCT_BaseReg.md)

Base register.

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<code>True</code> if the command can be executed, otherwise <code>false</code>.

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_CanUpdateEmptyValue_STNCInterpreter_INCT_BaseReg_"></a> CanUpdateEmptyValue\(INCT\_BaseReg\)

Checks if an empty value can be updated in the register.

```csharp
protected virtual bool CanUpdateEmptyValue(INCT_BaseReg baseRegister)
```

#### Parameters

`baseRegister` [INCT\_BaseReg](STNCInterpreter.INCT_BaseReg.md)

Base register.

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<code>True</code> if the value can be updated, otherwise <code>false</code>.

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_ClearInterfaces"></a> ClearInterfaces\(\)

Clears references to used interfaces.

```csharp
protected virtual void ClearInterfaces()
```

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_CreateRegisters"></a> CreateRegisters\(\)

Creates a set of registers for the interpreter.

```csharp
protected virtual void CreateRegisters()
```

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_DefineRegister_System_String_System_Int32__"></a> DefineRegister\(string, out int\)

Determines the register index by its address.

```csharp
public virtual bool DefineRegister(string address, out int index)
```

#### Parameters

`address` [string](https://learn.microsoft.com/dotnet/api/system.string)

Register address.

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Output parameter containing the register index.

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<code>True</code> if the register is defined, otherwise false.

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_EndOfProgram"></a> EndOfProgram\(\)

Checks if the program is completed.

```csharp
public virtual bool EndOfProgram()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<code>True</code> if the program is completed, otherwise <code>false</code>.

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_ExecuteParameterCommand_System_IntPtr_"></a> ExecuteParameterCommand\(nint\)

Executes a command associated with the parameter in the context of program interpretation.

```csharp
protected abstract void ExecuteParameterCommand(nint executionParameter)
```

#### Parameters

`executionParameter` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

Pointer to the command parameter.

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_Finalize"></a> \~AbstractInterpreter\(\)

Destructor for the [AbstractInterpreter](DotNet.Interpreter.Helper.AbstractInterpreter.md) class.

```csharp
protected ~AbstractInterpreter()
```

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_GetIdentifier"></a> GetIdentifier\(\)

Returns the unique identifier of the interpreter.

```csharp
public virtual string GetIdentifier()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

Identifier string.

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_GetRegisters"></a> GetRegisters\(\)

Returns the register list of the interpreter.

```csharp
public virtual INCT_RegisterList GetRegisters()
```

#### Returns

 [INCT\_RegisterList](STNCInterpreter.INCT_RegisterList.md)

Register list object implementing INCT_RegisterList.

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_Initialize"></a> Initialize\(\)

Initializes the interpreter.

```csharp
public virtual void Initialize()
```

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_Interprete_System_Int32_"></a> Interprete\(int\)

Performs interpretation of a command by its number in the execution array.

```csharp
public virtual void Interprete(int executionNumber)
```

#### Parameters

`executionNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Command number for execution.

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_NextOperation"></a> NextOperation\(\)

Performs actions required after transitioning to the next operation.

```csharp
public abstract void NextOperation()
```

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_SetInterface_System_Object_"></a> SetInterface\(object\)

Sets the interfaces required for interpreter operation.

```csharp
public virtual void SetInterface(object interfaceObj)
```

#### Parameters

`interfaceObj` [object](https://learn.microsoft.com/dotnet/api/system.object)

Interface object.

### <a id="DotNet_Interpreter_Helper_AbstractInterpreter_TransLine_System_String_System_Int32__System_Boolean__System_Boolean__"></a> TransLine\(string, out int, out bool, out bool\)

Processes a control program string, returning the number of processed characters and signals to move to the next line or interrupt the current line.

```csharp
public virtual void TransLine(string currentLine, out int processedChars, out bool nextLine, out bool breakLine)
```

#### Parameters

`currentLine` [string](https://learn.microsoft.com/dotnet/api/system.string)

Current line of the control program.

`processedChars` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Number of processed characters.

`nextLine` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Flag indicating the need to move to the next line.

`breakLine` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Flag indicating the need to interrupt the processing of the current line.

