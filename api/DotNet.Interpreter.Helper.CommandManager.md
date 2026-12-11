# <a id="DotNet_Interpreter_Helper_CommandManager"></a> Class CommandManager

Namespace: [DotNet.Interpreter.Helper](DotNet.Interpreter.Helper.md)  
Assembly: DotNet.Interpreter.Helper.dll  

Class responsible for managing interpreter commands.

```csharp
public class CommandManager
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CommandManager](DotNet.Interpreter.Helper.CommandManager.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Remarks

Initializes a new instance of the [CommandManager](DotNet.Interpreter.Helper.CommandManager.md) class.

## Constructors

### <a id="DotNet_Interpreter_Helper_CommandManager__ctor_DotNet_Interpreter_Helper_AbstractInterpreter_"></a> CommandManager\(AbstractInterpreter\)

Class responsible for managing interpreter commands.

```csharp
public CommandManager(AbstractInterpreter owner)
```

#### Parameters

`owner` [AbstractInterpreter](DotNet.Interpreter.Helper.AbstractInterpreter.md)

Interpreter that owns this command manager.

#### Remarks

Initializes a new instance of the [CommandManager](DotNet.Interpreter.Helper.CommandManager.md) class.

## Methods

### <a id="DotNet_Interpreter_Helper_CommandManager_Add_System_IntPtr_DotNet_Interpreter_Helper_ExecutionProcedureHandler_"></a> Add\(nint, ExecutionProcedureHandler\)

Adds a new command to the execution array with an optional procedure call.

```csharp
public int Add(nint commandPtr, ExecutionProcedureHandler procedure = null)
```

#### Parameters

`commandPtr` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

Pointer to the command.

`procedure` [ExecutionProcedureHandler](DotNet.Interpreter.Helper.ExecutionProcedureHandler.md)

Procedure to be called after successful command addition (optional).

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

Index of the added command or<code>-1</code> if the command was not added.

### <a id="DotNet_Interpreter_Helper_CommandManager_InsertBefore_System_IntPtr_System_IntPtr_"></a> InsertBefore\(nint, nint\)

Inserts a command before the specified command.

```csharp
public int InsertBefore(nint beforeCommandPtr, nint commandPtr)
```

#### Parameters

`beforeCommandPtr` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

Pointer to the command before which the new command will be inserted.

`commandPtr` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

Pointer to the command to be inserted.

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

Index of the inserted command or <code>-1</code> if the command was not inserted.

### <a id="DotNet_Interpreter_Helper_CommandManager_IsActive_System_String_System_Double___"></a> IsActive\(string, double\[\]\)

Checks if a register with the specified name and (optionally) value is active.

```csharp
[Obsolete("Use other overloaded IsActive methods instead")]
public bool IsActive(string registerName, double[] expectedValues = null)
```

#### Parameters

`registerName` [string](https://learn.microsoft.com/dotnet/api/system.string)

[Register](DotNet.Interpreter.Helper.Register.md) name.

`expectedValues` [double](https://learn.microsoft.com/dotnet/api/system.double)\[\]

Expected register values (if null or empty array, value validation is not performed).

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<code>True</code> if the register is active and meets the criteria, otherwise <code>false</code>.

### <a id="DotNet_Interpreter_Helper_CommandManager_IsActive_System_IntPtr_"></a> IsActive\(nint\)

Checks if a command is active by its pointer.

```csharp
public bool IsActive(nint commandPtr)
```

#### Parameters

`commandPtr` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

Pointer to the command.

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<code>True</code> if the command is active, otherwise <code>false</code>.

### <a id="DotNet_Interpreter_Helper_CommandManager_IsActive_DotNet_Interpreter_Helper_Register_DotNet_Interpreter_Helper_ValueValidationProcedureHandler_"></a> IsActive\(Register, ValueValidationProcedureHandler\)

Checks if a register is active and its value satisfies the specified condition.

```csharp
public bool IsActive(Register register, ValueValidationProcedureHandler validationProcedure)
```

#### Parameters

`register` [Register](DotNet.Interpreter.Helper.Register.md)

[Register](DotNet.Interpreter.Helper.Register.md) to check.

`validationProcedure` [ValueValidationProcedureHandler](DotNet.Interpreter.Helper.ValueValidationProcedureHandler.md)

Delegate that defines the validation condition for the register value.

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<code>True</code> if the register is active and meets the condition, otherwise <code>false</code>.

### <a id="DotNet_Interpreter_Helper_CommandManager_IsValueInArray_System_Double_System_Double___"></a> IsValueInArray\(double, double\[\]\)

Checks if a specified floating-point number exists in an array of floating-point numbers.

```csharp
public static bool IsValueInArray(double value, double[] values)
```

#### Parameters

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

Floating-point number to search for.

`values` [double](https://learn.microsoft.com/dotnet/api/system.double)\[\]

Array of floating-point numbers to search in.

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<code>True</code> if the value is found in the array, otherwise <code>false</code>.

