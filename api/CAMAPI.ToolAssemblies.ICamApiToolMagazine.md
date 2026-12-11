# <a id="CAMAPI_ToolAssemblies_ICamApiToolMagazine"></a> Interface ICamApiToolMagazine

Namespace: [CAMAPI.ToolAssemblies](CAMAPI.ToolAssemblies.md)  
Assembly: CAMAPI.ToolAssemblies.dll  

```csharp
[Guid("0FCD6150-8BBB-4999-8C1B-DD0BDE82F445")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiToolMagazine
```

## Methods

### <a id="CAMAPI_ToolAssemblies_ICamApiToolMagazine_GetCaption_CAMAPI_ResultStatus_TResultStatus__"></a> GetCaption\(out TResultStatus\)

```csharp
string GetCaption(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ToolAssemblies_ICamApiToolMagazine_GetFirstFreePosition_CAMAPI_ResultStatus_TResultStatus__"></a> GetFirstFreePosition\(out TResultStatus\)

```csharp
int GetFirstFreePosition(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ToolAssemblies_ICamApiToolMagazine_GetIsUnlimited_CAMAPI_ResultStatus_TResultStatus__"></a> GetIsUnlimited\(out TResultStatus\)

```csharp
bool GetIsUnlimited(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ToolAssemblies_ICamApiToolMagazine_GetName_CAMAPI_ResultStatus_TResultStatus__"></a> GetName\(out TResultStatus\)

```csharp
string GetName(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ToolAssemblies_ICamApiToolMagazine_GetTool_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetTool\(int, out TResultStatus\)

```csharp
ICamApiMachineToolNode GetTool(int Index, out TResultStatus ResultStatus)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiMachineToolNode](CAMAPI.ToolAssemblies.ICamApiMachineToolNode.md)

### <a id="CAMAPI_ToolAssemblies_ICamApiToolMagazine_GetToolsCount_CAMAPI_ResultStatus_TResultStatus__"></a> GetToolsCount\(out TResultStatus\)

```csharp
int GetToolsCount(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

