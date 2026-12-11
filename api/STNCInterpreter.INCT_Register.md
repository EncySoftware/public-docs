# <a id="STNCInterpreter_INCT_Register"></a> Interface INCT\_Register

Namespace: [STNCInterpreter](STNCInterpreter.md)  
Assembly: STNCInterpreter.dll  

```csharp
[Guid("47F76EBC-1A36-4E0E-968D-488C15BC012D")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface INCT_Register
```

## Properties

### <a id="STNCInterpreter_INCT_Register_Addr"></a> Addr

```csharp
string Addr { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STNCInterpreter_INCT_Register_AfterPoint"></a> AfterPoint

```csharp
int AfterPoint { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_Register_BeforePoint"></a> BeforePoint

```csharp
int BeforePoint { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_Register_Comment"></a> Comment

```csharp
string Comment { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STNCInterpreter_INCT_Register_Id"></a> Id

```csharp
string Id { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STNCInterpreter_INCT_Register_LeadingZeros"></a> LeadingZeros

```csharp
bool LeadingZeros { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_Register_Modal"></a> Modal

```csharp
bool Modal { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_Register_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STNCInterpreter_INCT_Register_Point"></a> Point

```csharp
TNCPoint Point { get; }
```

#### Property Value

 [TNCPoint](STNCInterpreter.TNCPoint.md)

### <a id="STNCInterpreter_INCT_Register_Sign"></a> Sign

```csharp
TNCSign Sign { get; }
```

#### Property Value

 [TNCSign](STNCInterpreter.TNCSign.md)

### <a id="STNCInterpreter_INCT_Register_TrailingZeroes"></a> TrailingZeroes

```csharp
bool TrailingZeroes { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_Register_ValueAvail"></a> ValueAvail

```csharp
TNCValueAvailType ValueAvail { get; }
```

#### Property Value

 [TNCValueAvailType](STNCInterpreter.TNCValueAvailType.md)

### <a id="STNCInterpreter_INCT_Register_Values"></a> Values

```csharp
INCT_RegisterValues Values { get; }
```

#### Property Value

 [INCT\_RegisterValues](STNCInterpreter.INCT\_RegisterValues.md)

