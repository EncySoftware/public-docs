# <a id="DotNet_Interpreter_Helper_Register"></a> Class Register

Namespace: [DotNet.Interpreter.Helper](DotNet.Interpreter.Helper.md)  
Assembly: DotNet.Interpreter.Helper.dll  

Class representing a register.
Implements [INCT\_Register](STNCInterpreter.INCT_Register.md) and [INCT\_RegisterValues](STNCInterpreter.INCT_RegisterValues.md) interfaces.

```csharp
public sealed class Register : INCT_Register, INCT_RegisterValues
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Register](DotNet.Interpreter.Helper.Register.md)

#### Implements

[INCT\_Register](STNCInterpreter.INCT_Register.md), 
[INCT\_RegisterValues](STNCInterpreter.INCT_RegisterValues.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Remarks

Register constructor.

## Constructors

### <a id="DotNet_Interpreter_Helper_Register__ctor_System_String_System_String_System_String_System_String_STNCInterpreter_TNCSign_STNCInterpreter_TNCPoint_System_Int32_System_Int32_System_Boolean_System_Boolean_STNCInterpreter_TNCValueAvailType_System_Double___System_Boolean_DotNet_Interpreter_Helper_RegisterCommandHandler_"></a> Register\(string, string, string, string, TNCSign, TNCPoint, int, int, bool, bool, TNCValueAvailType, double\[\], bool, RegisterCommandHandler\)

Class representing a register.
Implements [INCT\_Register](STNCInterpreter.INCT_Register.md) and [INCT\_RegisterValues](STNCInterpreter.INCT_RegisterValues.md) interfaces.

```csharp
public Register(string address, string id, string name, string comment, TNCSign sign, TNCPoint point, int beforePoint, int afterPoint, bool leadingZeros, bool trailingZeroes, TNCValueAvailType valueAvailability, double[] values, bool isModal, RegisterCommandHandler commandHandler)
```

#### Parameters

`address` [string](https://learn.microsoft.com/dotnet/api/system.string)

Register address.

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

Register identifier in the machine kinematic schema.

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

Unique register name.

`comment` [string](https://learn.microsoft.com/dotnet/api/system.string)

Register comment.

`sign` [TNCSign](STNCInterpreter.TNCSign.md)

Register sign type (unsigned / negative only / positive and negative).

`point` [TNCPoint](STNCInterpreter.TNCPoint.md)

Register decimal point type (no point / point may or may not be present / point always present).

`beforePoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Number of digits before the decimal point.

`afterPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Number of digits after the decimal point.

`leadingZeros` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Flag indicating the presence of leading zeros.

`trailingZeroes` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Flag indicating the presence of trailing (non-significant) zeros.

`valueAvailability` [TNCValueAvailType](STNCInterpreter.TNCValueAvailType.md)

Register type (register consists of address and value / register consists of address only / register may consist of either address only or address and value).

`values` [double](https://learn.microsoft.com/dotnet/api/system.double)\[\]

List of register values.

`isModal` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Flag indicating register modality.

`commandHandler` [RegisterCommandHandler](DotNet.Interpreter.Helper.RegisterCommandHandler.md)

Executable command.

#### Remarks

Register constructor.

## Properties

### <a id="DotNet_Interpreter_Helper_Register_Addr"></a> Addr

Property for accessing the register address.

```csharp
public string Addr { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="DotNet_Interpreter_Helper_Register_AfterPoint"></a> AfterPoint

Property for accessing the number of digits after the decimal point.

```csharp
public int AfterPoint { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="DotNet_Interpreter_Helper_Register_BeforePoint"></a> BeforePoint

Property for accessing the number of digits before the decimal point.

```csharp
public int BeforePoint { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="DotNet_Interpreter_Helper_Register_CommandHandler"></a> CommandHandler

Property for accessing the executable command.

```csharp
public RegisterCommandHandler CommandHandler { get; }
```

#### Property Value

 [RegisterCommandHandler](DotNet.Interpreter.Helper.RegisterCommandHandler.md)

### <a id="DotNet_Interpreter_Helper_Register_Comment"></a> Comment

Property for accessing the register comment.

```csharp
public string Comment { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="DotNet_Interpreter_Helper_Register_Count"></a> Count

Gets the number of values in the register.

```csharp
public int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="DotNet_Interpreter_Helper_Register_Id"></a> Id

Property for accessing the register identifier in the machine kinematic schema.

```csharp
public string Id { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="DotNet_Interpreter_Helper_Register_Index"></a> Index

Register index in the system.

```csharp
public int Index { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="DotNet_Interpreter_Helper_Register_LeadingZeros"></a> LeadingZeros

Property for accessing the flag for leading zeros.

```csharp
public bool LeadingZeros { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="DotNet_Interpreter_Helper_Register_LinkedBaseRegister"></a> LinkedBaseRegister

Base register linked to this register.

```csharp
public INCT_BaseReg LinkedBaseRegister { get; set; }
```

#### Property Value

 [INCT\_BaseReg](STNCInterpreter.INCT_BaseReg.md)

### <a id="DotNet_Interpreter_Helper_Register_Modal"></a> Modal

Property for accessing the register modality.

```csharp
public bool Modal { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="DotNet_Interpreter_Helper_Register_Name"></a> Name

Property for accessing the unique register name.

```csharp
public string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="DotNet_Interpreter_Helper_Register_Point"></a> Point

Property for accessing the register decimal point type.

```csharp
public TNCPoint Point { get; }
```

#### Property Value

 [TNCPoint](STNCInterpreter.TNCPoint.md)

### <a id="DotNet_Interpreter_Helper_Register_Sign"></a> Sign

Property for accessing the register sign type.

```csharp
public TNCSign Sign { get; }
```

#### Property Value

 [TNCSign](STNCInterpreter.TNCSign.md)

### <a id="DotNet_Interpreter_Helper_Register_TrailingZeroes"></a> TrailingZeroes

Property for accessing the flag for trailing (non-significant) zeros.

```csharp
public bool TrailingZeroes { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="DotNet_Interpreter_Helper_Register_ValueAvail"></a> ValueAvail

Property for accessing the register type.

```csharp
public TNCValueAvailType ValueAvail { get; }
```

#### Property Value

 [TNCValueAvailType](STNCInterpreter.TNCValueAvailType.md)

### <a id="DotNet_Interpreter_Helper_Register_Values"></a> Values

Property for accessing the list of register values.

```csharp
public INCT_RegisterValues Values { get; }
```

#### Property Value

 [INCT\_RegisterValues](STNCInterpreter.INCT_RegisterValues.md)

### <a id="DotNet_Interpreter_Helper_Register_Item_System_Int32_"></a> this\[int\]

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

### <a id="DotNet_Interpreter_Helper_Register_Finalize"></a> \~Register\(\)

Destructor for the [Register](DotNet.Interpreter.Helper.Register.md) class.

```csharp
protected ~Register()
```

