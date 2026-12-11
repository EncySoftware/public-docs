# <a id="CAMIPC_ToolAssemblies_ICamIpcTechOperationWithToolAssembly"></a> Interface ICamIpcTechOperationWithToolAssembly

Namespace: [CAMIPC.ToolAssemblies](CAMIPC.ToolAssemblies.md)  
Assembly: CAMIPC.ToolAssemblies.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("AAE8DA4E-8B90-41E8-AFDC-6DB85D2E7A29")]
public interface ICamIpcTechOperationWithToolAssembly
```

## Properties

### <a id="CAMIPC_ToolAssemblies_ICamIpcTechOperationWithToolAssembly_ToolNodeID"></a> ToolNodeID

```csharp
int ToolNodeID { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_ToolAssemblies_ICamIpcTechOperationWithToolAssembly_ClearTool_CAMIPC_ExecuteContext_TExecuteContext__"></a> ClearTool\(ref TExecuteContext\)

```csharp
void ClearTool(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ToolAssemblies_ICamIpcTechOperationWithToolAssembly_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolAssemblies_ICamIpcTechOperationWithToolAssembly_InstallTool_CAMIPC_ToolAssemblies_ICamIpcToolComponent_CAMAPI_Generic_List_IListString_CAMAPI_Generic_List_IListString_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> InstallTool\(ICamIpcToolComponent, IListString, IListString, bool, ref TExecuteContext\)

```csharp
int InstallTool(ICamIpcToolComponent Tool, IListString PreferredAdapters, IListString PreferredLibraries, bool AllowUnknownAdapter, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Tool` [ICamIpcToolComponent](CAMIPC.ToolAssemblies.ICamIpcToolComponent.md)

`PreferredAdapters` [IListString](CAMAPI.Generic.List.IListString.md)

`PreferredLibraries` [IListString](CAMAPI.Generic.List.IListString.md)

`AllowUnknownAdapter` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ToolAssemblies_ICamIpcTechOperationWithToolAssembly_SetTool_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetTool\(int, ref TExecuteContext\)

```csharp
void SetTool(int ToolNodeID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ToolNodeID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

