# <a id="CAMIPC_ToolAssemblies_ICamIpcMachineToolNode"></a> Interface ICamIpcMachineToolNode

Namespace: [CAMIPC.ToolAssemblies](CAMIPC.ToolAssemblies.md)  
Assembly: CAMIPC.ToolAssemblies.dll  

```csharp
[Guid("8CE8C78C-9251-49AE-9215-E7145950CC26")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMachineToolNode
```

## Properties

### <a id="CAMIPC_ToolAssemblies_ICamIpcMachineToolNode_NodeID"></a> NodeID

```csharp
int NodeID { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_ToolAssemblies_ICamIpcMachineToolNode_GetAdapters_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAdapters\(ref TExecuteContext\)

```csharp
IListString GetAdapters(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_ToolAssemblies_ICamIpcMachineToolNode_GetCaption_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCaption\(ref TExecuteContext\)

```csharp
string GetCaption(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolAssemblies_ICamIpcMachineToolNode_GetComponent_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetComponent\(ref TExecuteContext\)

```csharp
ICamIpcToolComponent GetComponent(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcToolComponent](CAMIPC.ToolAssemblies.ICamIpcToolComponent.md)

### <a id="CAMIPC_ToolAssemblies_ICamIpcMachineToolNode_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolAssemblies_ICamIpcMachineToolNode_GetMagazineName_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMagazineName\(ref TExecuteContext\)

```csharp
string GetMagazineName(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolAssemblies_ICamIpcMachineToolNode_GetPosition_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPosition\(ref TExecuteContext\)

```csharp
int GetPosition(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

