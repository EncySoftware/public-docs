# <a id="DotNet_Interpreter_Helper_RegisterValues"></a> Class RegisterValues

Namespace: [DotNet.Interpreter.Helper](DotNet.Interpreter.Helper.md)  
Assembly: DotNet.Interpreter.Helper.dll  

Class for working with register values.
Implements the [INCT\_RegisterValues](STNCInterpreter.INCT_RegisterValues.md) interface.

```csharp
public sealed class RegisterValues : INCT_RegisterValues
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[RegisterValues](DotNet.Interpreter.Helper.RegisterValues.md)

#### Implements

[INCT\_RegisterValues](STNCInterpreter.INCT_RegisterValues.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="DotNet_Interpreter_Helper_RegisterValues__ctor"></a> RegisterValues\(\)

```csharp
public RegisterValues()
```

## Properties

### <a id="DotNet_Interpreter_Helper_RegisterValues_Count"></a> Count

Returns the number of register values.

```csharp
public int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="DotNet_Interpreter_Helper_RegisterValues_Item_System_Int32_"></a> this\[int\]

Gets the register value at the specified index.

```csharp
public double this[int index] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Exceptions

 [IndexOutOfRangeException](https://learn.microsoft.com/dotnet/api/system.indexoutofrangeexception)

Thrown when index is out of range or values array is null.

## Methods

### <a id="DotNet_Interpreter_Helper_RegisterValues_Add_System_Double_"></a> Add\(double\)

Adds a new value to the list of register values.

```csharp
public void Add(double value)
```

#### Parameters

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

Value to add.

