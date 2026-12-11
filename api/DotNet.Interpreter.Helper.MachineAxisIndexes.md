# <a id="DotNet_Interpreter_Helper_MachineAxisIndexes"></a> Class MachineAxisIndexes

Namespace: [DotNet.Interpreter.Helper](DotNet.Interpreter.Helper.md)  
Assembly: DotNet.Interpreter.Helper.dll  

Class containing machine axis indexes.
Provides mapping between axis name and its index in the control system.

```csharp
public class MachineAxisIndexes
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MachineAxisIndexes](DotNet.Interpreter.Helper.MachineAxisIndexes.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Remarks

Initializes a new instance of the [MachineAxisIndexes](DotNet.Interpreter.Helper.MachineAxisIndexes.md) class.

## Constructors

### <a id="DotNet_Interpreter_Helper_MachineAxisIndexes__ctor_STNCInterpreter_INCT_Kernel2_STNCInterpreter_INCT_Equipment_STNCInterpreter_INCT_SysState_"></a> MachineAxisIndexes\(INCT\_Kernel2, INCT\_Equipment, INCT\_SysState\)

Class containing machine axis indexes.
Provides mapping between axis name and its index in the control system.

```csharp
public MachineAxisIndexes(INCT_Kernel2 kernel, INCT_Equipment equipment, INCT_SysState systemState)
```

#### Parameters

`kernel` [INCT\_Kernel2](STNCInterpreter.INCT_Kernel2.md)

System kernel interface.

`equipment` [INCT\_Equipment](STNCInterpreter.INCT_Equipment.md)

Interface for equipment interaction and obtaining axis information.

`systemState` [INCT\_SysState](STNCInterpreter.INCT_SysState.md)

Interface for accessing system state.

#### Remarks

Initializes a new instance of the [MachineAxisIndexes](DotNet.Interpreter.Helper.MachineAxisIndexes.md) class.

#### Exceptions

 [ArgumentNullException](https://learn.microsoft.com/dotnet/api/system.argumentnullexception)

Thrown if any parameter is null.

## Properties

### <a id="DotNet_Interpreter_Helper_MachineAxisIndexes_GetAxis"></a> GetAxis

Gets the dictionary containing the mapping between axis name and its index.

```csharp
public Dictionary<string, int> GetAxis { get; }
```

#### Property Value

 [Dictionary](https://learn.microsoft.com/dotnet/api/system.collections.generic.dictionary\-2)<[string](https://learn.microsoft.com/dotnet/api/system.string), [int](https://learn.microsoft.com/dotnet/api/system.int32)\>

### <a id="DotNet_Interpreter_Helper_MachineAxisIndexes_XAxis"></a> XAxis

Gets the index of the X axis in the machine coordinate system.

```csharp
public int XAxis { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="DotNet_Interpreter_Helper_MachineAxisIndexes_YAxis"></a> YAxis

Gets the index of the Y axis in the machine coordinate system.

```csharp
public int YAxis { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="DotNet_Interpreter_Helper_MachineAxisIndexes_ZAxis"></a> ZAxis

Gets the index of the Z axis in the machine coordinate system.

```csharp
public int ZAxis { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="DotNet_Interpreter_Helper_MachineAxisIndexes_Finalize"></a> \~MachineAxisIndexes\(\)

Destructor of the [MachineAxisIndexes](DotNet.Interpreter.Helper.MachineAxisIndexes.md) class. Releases resources.

```csharp
protected ~MachineAxisIndexes()
```

### <a id="DotNet_Interpreter_Helper_MachineAxisIndexes_GetAxisByRegister_System_String_"></a> GetAxisByRegister\(string\)

Gets the axis index by its name.

```csharp
public int GetAxisByRegister(string axisName)
```

#### Parameters

`axisName` [string](https://learn.microsoft.com/dotnet/api/system.string)

Axis name.

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

Axis index or -1 if the axis is not found.

### <a id="DotNet_Interpreter_Helper_MachineAxisIndexes_InitializeAxes_DotNet_Interpreter_Helper_RegisterManager_"></a> InitializeAxes\(RegisterManager\)

Initializes axis indexes based on system registers (for milling machines).
Maps register names to axis indexes from equipment configuration.

```csharp
public void InitializeAxes(RegisterManager registers)
```

#### Parameters

`registers` [RegisterManager](DotNet.Interpreter.Helper.RegisterManager.md)

Collection of system registers.

#### Exceptions

 [ArgumentNullException](https://learn.microsoft.com/dotnet/api/system.argumentnullexception)

Thrown if <code class="paramref">registers</code> is null.

### <a id="DotNet_Interpreter_Helper_MachineAxisIndexes_InitializeAxes_DotNet_Interpreter_Helper_RegisterManager_DotNet_Interpreter_Helper_CurrentOperationAxisIndex___"></a> InitializeAxes\(RegisterManager, CurrentOperationAxisIndex\[\]\)

Initializes axis indexes based on system registers and current operation information (for turning-milling machines).
Takes into account the correspondence of axis identifiers to their ordinal numbers in the current operation.

```csharp
public void InitializeAxes(RegisterManager registers, CurrentOperationAxisIndex[] currentOperationAxisIndices)
```

#### Parameters

`registers` [RegisterManager](DotNet.Interpreter.Helper.RegisterManager.md)

Collection of system registers.

`currentOperationAxisIndices` [CurrentOperationAxisIndex](DotNet.Interpreter.Helper.CurrentOperationAxisIndex.md)\[\]

Array of axis indexes for the current operation.

#### Exceptions

 [ArgumentNullException](https://learn.microsoft.com/dotnet/api/system.argumentnullexception)

Thrown if <code class="paramref">registers</code> or <code class="paramref">currentOperationAxisIndices</code> is null.

### <a id="DotNet_Interpreter_Helper_MachineAxisIndexes_InitializeLinearMotionFormerAxis_STNCFormers_INCT_LinearMotionFormer_"></a> InitializeLinearMotionFormerAxis\(INCT\_LinearMotionFormer\)

Initializes linear axis indexes in the toolpath former.

```csharp
public void InitializeLinearMotionFormerAxis(INCT_LinearMotionFormer linearMotionFormer)
```

#### Parameters

`linearMotionFormer` [INCT\_LinearMotionFormer](STNCFormers.INCT_LinearMotionFormer.md)

Linear motion former interface.

#### Exceptions

 [ArgumentNullException](https://learn.microsoft.com/dotnet/api/system.argumentnullexception)

Thrown if <code class="paramref">linearMotionFormer</code> is null.

### <a id="DotNet_Interpreter_Helper_MachineAxisIndexes_InitializeLinearMotionFormerSpindleAxis_STNCFormers_INCT_LinearMotionFormer_"></a> InitializeLinearMotionFormerSpindleAxis\(INCT\_LinearMotionFormer\)

Initializes spindle axis indexes in the toolpath former.

```csharp
public void InitializeLinearMotionFormerSpindleAxis(INCT_LinearMotionFormer linearMotionFormer)
```

#### Parameters

`linearMotionFormer` [INCT\_LinearMotionFormer](STNCFormers.INCT_LinearMotionFormer.md)

Linear motion former interface.

#### Exceptions

 [ArgumentNullException](https://learn.microsoft.com/dotnet/api/system.argumentnullexception)

Thrown if <code class="paramref">linearMotionFormer</code> is null.

### <a id="DotNet_Interpreter_Helper_MachineAxisIndexes_IsCorrectAxis_System_String_System_Int32__"></a> IsCorrectAxis\(string, out int\)

Checks if an axis with the specified name exists in the machine configuration and returns its index.
If the axis is not found, displays a warning (once for each axis name).

```csharp
public bool IsCorrectAxis(string axisName, out int axisIndex)
```

#### Parameters

`axisName` [string](https://learn.microsoft.com/dotnet/api/system.string)

Axis name.

`axisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Variable to return the axis index. Returns -1 if the axis is not found.

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<code>True</code> if the axis is found, otherwise - <code>false</code>.

#### Exceptions

 [ArgumentNullException](https://learn.microsoft.com/dotnet/api/system.argumentnullexception)

Thrown if <code class="paramref">axisName</code> is null.

