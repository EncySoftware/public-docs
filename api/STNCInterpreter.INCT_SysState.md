# <a id="STNCInterpreter_INCT_SysState"></a> Interface INCT\_SysState

Namespace: [STNCInterpreter](STNCInterpreter.md)  
Assembly: STNCInterpreter.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("E0088BD3-57DE-4163-8301-CA635434BE91")]
public interface INCT_SysState
```

## Properties

### <a id="STNCInterpreter_INCT_SysState_BR_ByIndex_System_Int32_"></a> BR\_ByIndex\[int\]

```csharp
INCT_BaseReg BR_ByIndex[int Index] { get; }
```

#### Property Value

 [INCT\_BaseReg](STNCInterpreter.INCT\_BaseReg.md)

### <a id="STNCInterpreter_INCT_SysState_BR_ByName_System_String_"></a> BR\_ByName\[string\]

```csharp
INCT_BaseReg BR_ByName[string Name] { get; }
```

#### Property Value

 [INCT\_BaseReg](STNCInterpreter.INCT\_BaseReg.md)

### <a id="STNCInterpreter_INCT_SysState_BR_Count"></a> BR\_Count

```csharp
int BR_Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="STNCInterpreter_INCT_SysState_FindFirstRegister_System_String_"></a> FindFirstRegister\(string\)

```csharp
INCT_BaseReg FindFirstRegister(string Addr)
```

#### Parameters

`Addr` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [INCT\_BaseReg](STNCInterpreter.INCT\_BaseReg.md)

### <a id="STNCInterpreter_INCT_SysState_FindNextRegister_System_Int32_System_String_"></a> FindNextRegister\(int, string\)

```csharp
INCT_BaseReg FindNextRegister(int FromIdx, string Addr)
```

#### Parameters

`FromIdx` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Addr` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [INCT\_BaseReg](STNCInterpreter.INCT\_BaseReg.md)

