# <a id="CAMIPC_ToolAssemblies_ICamIpcToolMagazine"></a> Interface ICamIpcToolMagazine

Namespace: [CAMIPC.ToolAssemblies](CAMIPC.ToolAssemblies.md)  
Assembly: CAMIPC.ToolAssemblies.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("C9625728-5FD7-4F62-A06D-D079F91DD39B")]
public interface ICamIpcToolMagazine
```

## Methods

### <a id="CAMIPC_ToolAssemblies_ICamIpcToolMagazine_GetCaption_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCaption\(ref TExecuteContext\)

```csharp
string GetCaption(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolAssemblies_ICamIpcToolMagazine_GetFirstFreePosition_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFirstFreePosition\(ref TExecuteContext\)

```csharp
int GetFirstFreePosition(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ToolAssemblies_ICamIpcToolMagazine_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolAssemblies_ICamIpcToolMagazine_GetIsUnlimited_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsUnlimited\(ref TExecuteContext\)

```csharp
bool GetIsUnlimited(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ToolAssemblies_ICamIpcToolMagazine_GetName_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetName\(ref TExecuteContext\)

```csharp
string GetName(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolAssemblies_ICamIpcToolMagazine_GetTool_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetTool\(int, ref TExecuteContext\)

```csharp
ICamIpcMachineToolNode GetTool(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMachineToolNode](CAMIPC.ToolAssemblies.ICamIpcMachineToolNode.md)

### <a id="CAMIPC_ToolAssemblies_ICamIpcToolMagazine_GetToolsCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetToolsCount\(ref TExecuteContext\)

```csharp
int GetToolsCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

