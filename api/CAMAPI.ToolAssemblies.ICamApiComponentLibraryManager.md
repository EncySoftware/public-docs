# <a id="CAMAPI_ToolAssemblies_ICamApiComponentLibraryManager"></a> Interface ICamApiComponentLibraryManager

Namespace: [CAMAPI.ToolAssemblies](CAMAPI.ToolAssemblies.md)  
Assembly: CAMAPI.ToolAssemblies.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("E8F0B76D-DCEA-486B-B3CF-EADE60BF63A3")]
public interface ICamApiComponentLibraryManager
```

## Methods

### <a id="CAMAPI_ToolAssemblies_ICamApiComponentLibraryManager_GetCount_CAMAPI_ResultStatus_TResultStatus__"></a> GetCount\(out TResultStatus\)

```csharp
int GetCount(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ToolAssemblies_ICamApiComponentLibraryManager_GetItem_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetItem\(int, out TResultStatus\)

```csharp
ICamApiComponentLibraryInfo GetItem(int Index, out TResultStatus ResultStatus)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiComponentLibraryInfo](CAMAPI.ToolAssemblies.ICamApiComponentLibraryInfo.md)

### <a id="CAMAPI_ToolAssemblies_ICamApiComponentLibraryManager_IndexOfPath_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> IndexOfPath\(string, out TResultStatus\)

```csharp
int IndexOfPath(string Path, out TResultStatus ResultStatus)
```

#### Parameters

`Path` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

