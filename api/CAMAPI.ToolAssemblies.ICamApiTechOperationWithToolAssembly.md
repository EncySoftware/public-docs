# <a id="CAMAPI_ToolAssemblies_ICamApiTechOperationWithToolAssembly"></a> Interface ICamApiTechOperationWithToolAssembly

Namespace: [CAMAPI.ToolAssemblies](CAMAPI.ToolAssemblies.md)  
Assembly: CAMAPI.ToolAssemblies.dll  

```csharp
[Guid("7B8A6444-B282-4703-A42E-93EBAE49BB0C")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiTechOperationWithToolAssembly
```

## Properties

### <a id="CAMAPI_ToolAssemblies_ICamApiTechOperationWithToolAssembly_ToolNodeID"></a> ToolNodeID

```csharp
int ToolNodeID { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_ToolAssemblies_ICamApiTechOperationWithToolAssembly_ClearTool_CAMAPI_ResultStatus_TResultStatus__"></a> ClearTool\(out TResultStatus\)

```csharp
void ClearTool(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ToolAssemblies_ICamApiTechOperationWithToolAssembly_InstallTool_CAMAPI_ToolAssemblies_ICamApiToolComponent_CAMAPI_Generic_List_IListString_CAMAPI_Generic_List_IListString_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> InstallTool\(ICamApiToolComponent, IListString, IListString, bool, out TResultStatus\)

```csharp
int InstallTool(ICamApiToolComponent Tool, IListString PreferredAdapters, IListString PreferredLibraries, bool AllowUnknownAdapter, out TResultStatus ResultStatus)
```

#### Parameters

`Tool` [ICamApiToolComponent](CAMAPI.ToolAssemblies.ICamApiToolComponent.md)

`PreferredAdapters` [IListString](CAMAPI.Generic.List.IListString.md)

`PreferredLibraries` [IListString](CAMAPI.Generic.List.IListString.md)

`AllowUnknownAdapter` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ToolAssemblies_ICamApiTechOperationWithToolAssembly_SetTool_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> SetTool\(int, out TResultStatus\)

```csharp
void SetTool(int ToolNodeID, out TResultStatus ResultStatus)
```

#### Parameters

`ToolNodeID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

