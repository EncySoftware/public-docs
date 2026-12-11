# <a id="STNCInterpreter_INCT_SysState2"></a> Interface INCT\_SysState2

Namespace: [STNCInterpreter](STNCInterpreter.md)  
Assembly: STNCInterpreter.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("31E3F5E0-21B6-4CBA-835A-215810488307")]
public interface INCT_SysState2 : INCT_SysState
```

#### Implements

[INCT\_SysState](STNCInterpreter.INCT\_SysState.md)

## Properties

### <a id="STNCInterpreter_INCT_SysState2_BR_ByIndex_System_Int32_"></a> BR\_ByIndex\[int\]

```csharp
INCT_BaseReg BR_ByIndex[int Index] { get; }
```

#### Property Value

 [INCT\_BaseReg](STNCInterpreter.INCT\_BaseReg.md)

### <a id="STNCInterpreter_INCT_SysState2_BR_ByName_System_String_"></a> BR\_ByName\[string\]

```csharp
INCT_BaseReg BR_ByName[string Name] { get; }
```

#### Property Value

 [INCT\_BaseReg](STNCInterpreter.INCT\_BaseReg.md)

### <a id="STNCInterpreter_INCT_SysState2_BR_Count"></a> BR\_Count

```csharp
int BR_Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_SysState2_Reg_ByIndex_System_Int32_"></a> Reg\_ByIndex\[int\]

```csharp
INCT_Register Reg_ByIndex[int Index] { get; }
```

#### Property Value

 [INCT\_Register](STNCInterpreter.INCT\_Register.md)

### <a id="STNCInterpreter_INCT_SysState2_Reg_ByName_System_String_"></a> Reg\_ByName\[string\]

```csharp
INCT_Register Reg_ByName[string Name] { get; }
```

#### Property Value

 [INCT\_Register](STNCInterpreter.INCT\_Register.md)

### <a id="STNCInterpreter_INCT_SysState2_Reg_Count"></a> Reg\_Count

```csharp
int Reg_Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_SysState2_SpindleState"></a> SpindleState

```csharp
INCT_SpindleState SpindleState { get; }
```

#### Property Value

 [INCT\_SpindleState](STNCInterpreter.INCT\_SpindleState.md)

## Methods

### <a id="STNCInterpreter_INCT_SysState2_FindFirstRegister_System_String_"></a> FindFirstRegister\(string\)

```csharp
INCT_BaseReg FindFirstRegister(string Addr)
```

#### Parameters

`Addr` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [INCT\_BaseReg](STNCInterpreter.INCT\_BaseReg.md)

### <a id="STNCInterpreter_INCT_SysState2_FindNextRegister_System_Int32_System_String_"></a> FindNextRegister\(int, string\)

```csharp
INCT_BaseReg FindNextRegister(int FromIdx, string Addr)
```

#### Parameters

`FromIdx` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Addr` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [INCT\_BaseReg](STNCInterpreter.INCT\_BaseReg.md)

