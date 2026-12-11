# <a id="CAMAPI_ToolsList_ICamApiMachiningToolsList"></a> Interface ICamApiMachiningToolsList

Namespace: [CAMAPI.ToolsList](CAMAPI.ToolsList.md)  
Assembly: CAMAPI.ToolsList.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("E6BC17B8-4425-4928-9C45-59A6B8BD1C64")]
public interface ICamApiMachiningToolsList
```

## Properties

### <a id="CAMAPI_ToolsList_ICamApiMachiningToolsList_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ToolsList_ICamApiMachiningToolsList_ToolInfo_System_Int32_"></a> ToolInfo\[int\]

```csharp
ICamApiMachiningToolInfo ToolInfo[int Index] { get; }
```

#### Property Value

 [ICamApiMachiningToolInfo](CAMAPI.ToolsList.ICamApiMachiningToolInfo.md)

## Methods

### <a id="CAMAPI_ToolsList_ICamApiMachiningToolsList_GetOperationsUsingTheTool_System_String_"></a> GetOperationsUsingTheTool\(string\)

```csharp
ICamApiMachiningToolOperationsIterator GetOperationsUsingTheTool(string ToolID)
```

#### Parameters

`ToolID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiMachiningToolOperationsIterator](CAMAPI.ToolsList.ICamApiMachiningToolOperationsIterator.md)

### <a id="CAMAPI_ToolsList_ICamApiMachiningToolsList_IndexOfToolID_System_String_"></a> IndexOfToolID\(string\)

```csharp
int IndexOfToolID(string ToolID)
```

#### Parameters

`ToolID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

