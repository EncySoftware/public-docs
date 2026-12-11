# <a id="DotNet_Interpreter_Helper_ToolRadiusCompensation"></a> Class ToolRadiusCompensation

Namespace: [DotNet.Interpreter.Helper](DotNet.Interpreter.Helper.md)  
Assembly: DotNet.Interpreter.Helper.dll  

Class for tool radius compensation.
Responsible for setting the radius compensation mode and executing the compensation command.

```csharp
public class ToolRadiusCompensation
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ToolRadiusCompensation](DotNet.Interpreter.Helper.ToolRadiusCompensation.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="DotNet_Interpreter_Helper_ToolRadiusCompensation__ctor"></a> ToolRadiusCompensation\(\)

Constructor for the [ToolRadiusCompensation](DotNet.Interpreter.Helper.ToolRadiusCompensation.md) class for tool radius compensation.

```csharp
public ToolRadiusCompensation()
```

## Properties

### <a id="DotNet_Interpreter_Helper_ToolRadiusCompensation_OffsetNumber"></a> OffsetNumber

Tool radius offset number in the offset table.

```csharp
public int OffsetNumber { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="DotNet_Interpreter_Helper_ToolRadiusCompensation_Compensate"></a> Compensate\(\)

Performs setting or resetting of tool radius compensation.

```csharp
public void Compensate()
```

### <a id="DotNet_Interpreter_Helper_ToolRadiusCompensation_Initialize_STNCInterpreter_INCT_CLData_"></a> Initialize\(INCT\_CLData\)

Initializes the tool radius compensation object with CLData interface.

```csharp
public void Initialize(INCT_CLData clData)
```

#### Parameters

`clData` [INCT\_CLData](STNCInterpreter.INCT_CLData.md)

Interface for interacting with toolpath data.

#### Exceptions

 [ArgumentNullException](https://learn.microsoft.com/dotnet/api/system.argumentnullexception)

If <code class="paramref">clData</code> is null.

### <a id="DotNet_Interpreter_Helper_ToolRadiusCompensation_InitializeBlock"></a> InitializeBlock\(\)

Initializes the radius compensation state for processing a new CNC program block.

```csharp
public void InitializeBlock()
```

### <a id="DotNet_Interpreter_Helper_ToolRadiusCompensation_SetCompensationMode_STNCInterpreter_TNCRadiusCompensationMode_"></a> SetCompensationMode\(TNCRadiusCompensationMode\)

Sets the tool radius compensation mode.

```csharp
public void SetCompensationMode(TNCRadiusCompensationMode newMode)
```

#### Parameters

`newMode` [TNCRadiusCompensationMode](STNCInterpreter.TNCRadiusCompensationMode.md)

New tool radius compensation mode.

