# <a id="CAMAPI_ToolAssemblies_ICamApiMachineTools"></a> Interface ICamApiMachineTools

Namespace: [CAMAPI.ToolAssemblies](CAMAPI.ToolAssemblies.md)  
Assembly: CAMAPI.ToolAssemblies.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("32F5805B-2ACA-4D6A-BA9E-1D0BE1EE4521")]
public interface ICamApiMachineTools
```

## Methods

### <a id="CAMAPI_ToolAssemblies_ICamApiMachineTools_ChangePosition_System_Int32_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> ChangePosition\(int, int, out TResultStatus\)

```csharp
void ChangePosition(int ToolNodeID, int Position, out TResultStatus ResultStatus)
```

#### Parameters

`ToolNodeID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Position` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ToolAssemblies_ICamApiMachineTools_DeleteTool_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> DeleteTool\(int, out TResultStatus\)

```csharp
void DeleteTool(int ToolNodeID, out TResultStatus ResultStatus)
```

#### Parameters

`ToolNodeID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ToolAssemblies_ICamApiMachineTools_FindTools_System_String_System_Double_System_Double_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> FindTools\(string, double, double, string, out TResultStatus\)

```csharp
ICamApiToolComponentList FindTools(string ToolType, double DiameterMin, double DiameterMax, string NameContains, out TResultStatus ResultStatus)
```

#### Parameters

`ToolType` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DiameterMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`DiameterMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`NameContains` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiToolComponentList](CAMAPI.ToolAssemblies.ICamApiToolComponentList.md)

### <a id="CAMAPI_ToolAssemblies_ICamApiMachineTools_GetMachineKit_CAMAPI_ResultStatus_TResultStatus__"></a> GetMachineKit\(out TResultStatus\)

```csharp
ICamApiComponentLibrary GetMachineKit(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiComponentLibrary](CAMAPI.ToolAssemblies.ICamApiComponentLibrary.md)

### <a id="CAMAPI_ToolAssemblies_ICamApiMachineTools_GetMagazine_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetMagazine\(int, out TResultStatus\)

```csharp
ICamApiToolMagazine GetMagazine(int Index, out TResultStatus ResultStatus)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiToolMagazine](CAMAPI.ToolAssemblies.ICamApiToolMagazine.md)

### <a id="CAMAPI_ToolAssemblies_ICamApiMachineTools_GetMagazinesCount_CAMAPI_ResultStatus_TResultStatus__"></a> GetMagazinesCount\(out TResultStatus\)

```csharp
int GetMagazinesCount(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ToolAssemblies_ICamApiMachineTools_GetToolOperations_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetToolOperations\(int, out TResultStatus\)

```csharp
IListString GetToolOperations(int ToolNodeID, out TResultStatus ResultStatus)
```

#### Parameters

`ToolNodeID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_ToolAssemblies_ICamApiMachineTools_ImportGTC_System_String_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> ImportGTC\(string, string, string, out TResultStatus\)

```csharp
ICamApiGTCImportResult ImportGTC(string PackagePath, string LibraryPath, string MagazineName, out TResultStatus ResultStatus)
```

#### Parameters

`PackagePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`MagazineName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiGTCImportResult](CAMAPI.ToolAssemblies.ICamApiGTCImportResult.md)

### <a id="CAMAPI_ToolAssemblies_ICamApiMachineTools_InstallTool_CAMAPI_ToolAssemblies_ICamApiToolComponent_System_String_System_Int32_CAMAPI_Generic_List_IListString_CAMAPI_Generic_List_IListString_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> InstallTool\(ICamApiToolComponent, string, int, IListString, IListString, bool, out TResultStatus\)

```csharp
int InstallTool(ICamApiToolComponent Tool, string MagazineName, int Position, IListString PreferredAdapters, IListString PreferredLibraries, bool AllowUnknownAdapter, out TResultStatus ResultStatus)
```

#### Parameters

`Tool` [ICamApiToolComponent](CAMAPI.ToolAssemblies.ICamApiToolComponent.md)

`MagazineName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Position` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`PreferredAdapters` [IListString](CAMAPI.Generic.List.IListString.md)

`PreferredLibraries` [IListString](CAMAPI.Generic.List.IListString.md)

`AllowUnknownAdapter` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

