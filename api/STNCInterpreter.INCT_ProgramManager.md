# <a id="STNCInterpreter_INCT_ProgramManager"></a> Interface INCT\_ProgramManager

Namespace: [STNCInterpreter](STNCInterpreter.md)  
Assembly: STNCInterpreter.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("28E5B0C4-ECF3-488C-B4AD-963D120A1225")]
public interface INCT_ProgramManager
```

## Properties

### <a id="STNCInterpreter_INCT_ProgramManager_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_ProgramManager_Name_System_Int32_"></a> Name\[int\]

```csharp
string Name[int Index] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="STNCInterpreter_INCT_ProgramManager_AddToOrderList_System_Int32_"></a> AddToOrderList\(int\)

```csharp
void AddToOrderList(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_ProgramManager_GetPartByIndex_System_Int32_"></a> GetPartByIndex\(int\)

```csharp
INCT_Program GetPartByIndex(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [INCT\_Program](STNCInterpreter.INCT\_Program.md)

### <a id="STNCInterpreter_INCT_ProgramManager_GetPartByLabels_System_String_System_String_"></a> GetPartByLabels\(string, string\)

```csharp
INCT_Program GetPartByLabels(string StartLabel, string StopLabel)
```

#### Parameters

`StartLabel` [string](https://learn.microsoft.com/dotnet/api/system.string)

`StopLabel` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [INCT\_Program](STNCInterpreter.INCT\_Program.md)

