# <a id="CAMIPC_ToolAssemblies_ICamIpcMachineTools"></a> Interface ICamIpcMachineTools

Namespace: [CAMIPC.ToolAssemblies](CAMIPC.ToolAssemblies.md)  
Assembly: CAMIPC.ToolAssemblies.dll  

```csharp
[Guid("551F9F9B-F2F2-4216-AF24-A0843CF7DFF3")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMachineTools
```

## Methods

### <a id="CAMIPC_ToolAssemblies_ICamIpcMachineTools_ChangePosition_System_Int32_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> ChangePosition\(int, int, ref TExecuteContext\)

```csharp
void ChangePosition(int ToolNodeID, int Position, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ToolNodeID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Position` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ToolAssemblies_ICamIpcMachineTools_DeleteTool_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> DeleteTool\(int, ref TExecuteContext\)

```csharp
void DeleteTool(int ToolNodeID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ToolNodeID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ToolAssemblies_ICamIpcMachineTools_FindTools_System_String_System_Double_System_Double_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> FindTools\(string, double, double, string, ref TExecuteContext\)

```csharp
ICamIpcToolComponentList FindTools(string ToolType, double DiameterMin, double DiameterMax, string NameContains, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ToolType` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DiameterMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`DiameterMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`NameContains` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcToolComponentList](CAMIPC.ToolAssemblies.ICamIpcToolComponentList.md)

### <a id="CAMIPC_ToolAssemblies_ICamIpcMachineTools_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolAssemblies_ICamIpcMachineTools_GetMachineKit_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMachineKit\(ref TExecuteContext\)

```csharp
ICamIpcComponentLibrary GetMachineKit(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcComponentLibrary](CAMIPC.ToolAssemblies.ICamIpcComponentLibrary.md)

### <a id="CAMIPC_ToolAssemblies_ICamIpcMachineTools_GetMagazine_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMagazine\(int, ref TExecuteContext\)

```csharp
ICamIpcToolMagazine GetMagazine(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcToolMagazine](CAMIPC.ToolAssemblies.ICamIpcToolMagazine.md)

### <a id="CAMIPC_ToolAssemblies_ICamIpcMachineTools_GetMagazinesCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMagazinesCount\(ref TExecuteContext\)

```csharp
int GetMagazinesCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ToolAssemblies_ICamIpcMachineTools_GetToolOperations_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetToolOperations\(int, ref TExecuteContext\)

```csharp
IListString GetToolOperations(int ToolNodeID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ToolNodeID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_ToolAssemblies_ICamIpcMachineTools_ImportGTC_System_String_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> ImportGTC\(string, string, string, ref TExecuteContext\)

```csharp
ICamIpcGTCImportResult ImportGTC(string PackagePath, string LibraryPath, string MagazineName, ref TExecuteContext ExecuteContext)
```

#### Parameters

`PackagePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`MagazineName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcGTCImportResult](CAMIPC.ToolAssemblies.ICamIpcGTCImportResult.md)

### <a id="CAMIPC_ToolAssemblies_ICamIpcMachineTools_InstallTool_CAMIPC_ToolAssemblies_ICamIpcToolComponent_System_String_System_Int32_CAMAPI_Generic_List_IListString_CAMAPI_Generic_List_IListString_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> InstallTool\(ICamIpcToolComponent, string, int, IListString, IListString, bool, ref TExecuteContext\)

```csharp
int InstallTool(ICamIpcToolComponent Tool, string MagazineName, int Position, IListString PreferredAdapters, IListString PreferredLibraries, bool AllowUnknownAdapter, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Tool` [ICamIpcToolComponent](CAMIPC.ToolAssemblies.ICamIpcToolComponent.md)

`MagazineName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Position` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`PreferredAdapters` [IListString](CAMAPI.Generic.List.IListString.md)

`PreferredLibraries` [IListString](CAMAPI.Generic.List.IListString.md)

`AllowUnknownAdapter` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

