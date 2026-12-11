# <a id="STNCInterpreter_INCT_ProgramManager2"></a> Interface INCT\_ProgramManager2

Namespace: [STNCInterpreter](STNCInterpreter.md)  
Assembly: STNCInterpreter.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("5A4E596C-7D3D-4CD4-970A-C266EBAA1E47")]
public interface INCT_ProgramManager2 : INCT_ProgramManager
```

#### Implements

[INCT\_ProgramManager](STNCInterpreter.INCT\_ProgramManager.md)

## Properties

### <a id="STNCInterpreter_INCT_ProgramManager2_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_ProgramManager2_Name_System_Int32_"></a> Name\[int\]

```csharp
string Name[int Index] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="STNCInterpreter_INCT_ProgramManager2_AddToOrderList_System_Int32_"></a> AddToOrderList\(int\)

```csharp
void AddToOrderList(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_ProgramManager2_GetPartByIndex_System_Int32_"></a> GetPartByIndex\(int\)

```csharp
INCT_Program GetPartByIndex(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [INCT\_Program](STNCInterpreter.INCT\_Program.md)

### <a id="STNCInterpreter_INCT_ProgramManager2_GetPartByLabels_System_String_System_String_"></a> GetPartByLabels\(string, string\)

```csharp
INCT_Program GetPartByLabels(string StartLabel, string StopLabel)
```

#### Parameters

`StartLabel` [string](https://learn.microsoft.com/dotnet/api/system.string)

`StopLabel` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [INCT\_Program](STNCInterpreter.INCT\_Program.md)

### <a id="STNCInterpreter_INCT_ProgramManager2_GetPartByLabelsFromCurPos_System_String_System_String_STNCInterpreter_TNCGetPartDirection_"></a> GetPartByLabelsFromCurPos\(string, string, TNCGetPartDirection\)

```csharp
INCT_Program GetPartByLabelsFromCurPos(string StartLabel, string StopLabel, TNCGetPartDirection Direction)
```

#### Parameters

`StartLabel` [string](https://learn.microsoft.com/dotnet/api/system.string)

`StopLabel` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Direction` [TNCGetPartDirection](STNCInterpreter.TNCGetPartDirection.md)

#### Returns

 [INCT\_Program](STNCInterpreter.INCT\_Program.md)

### <a id="STNCInterpreter_INCT_ProgramManager2_GetPartByRegisters_STNCInterpreter_INCT_Register_STNCInterpreter_INCT_RegisterValues_STNCInterpreter_INCT_Register_STNCInterpreter_INCT_RegisterValues_STNCInterpreter_TNCGetPartOrigin_"></a> GetPartByRegisters\(INCT\_Register, INCT\_RegisterValues, INCT\_Register, INCT\_RegisterValues, TNCGetPartOrigin\)

```csharp
INCT_Program GetPartByRegisters(INCT_Register StartReg, INCT_RegisterValues StartValues, INCT_Register StopReg, INCT_RegisterValues StopValues, TNCGetPartOrigin Origin)
```

#### Parameters

`StartReg` [INCT\_Register](STNCInterpreter.INCT\_Register.md)

`StartValues` [INCT\_RegisterValues](STNCInterpreter.INCT\_RegisterValues.md)

`StopReg` [INCT\_Register](STNCInterpreter.INCT\_Register.md)

`StopValues` [INCT\_RegisterValues](STNCInterpreter.INCT\_RegisterValues.md)

`Origin` [TNCGetPartOrigin](STNCInterpreter.TNCGetPartOrigin.md)

#### Returns

 [INCT\_Program](STNCInterpreter.INCT\_Program.md)

