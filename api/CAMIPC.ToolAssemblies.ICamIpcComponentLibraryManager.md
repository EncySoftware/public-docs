# <a id="CAMIPC_ToolAssemblies_ICamIpcComponentLibraryManager"></a> Interface ICamIpcComponentLibraryManager

Namespace: [CAMIPC.ToolAssemblies](CAMIPC.ToolAssemblies.md)  
Assembly: CAMIPC.ToolAssemblies.dll  

```csharp
[Guid("C694F5D7-B713-4F1E-A445-21E806987924")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcComponentLibraryManager
```

## Methods

### <a id="CAMIPC_ToolAssemblies_ICamIpcComponentLibraryManager_GetCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCount\(ref TExecuteContext\)

```csharp
int GetCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ToolAssemblies_ICamIpcComponentLibraryManager_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolAssemblies_ICamIpcComponentLibraryManager_GetItem_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetItem\(int, ref TExecuteContext\)

```csharp
ICamIpcComponentLibraryInfo GetItem(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcComponentLibraryInfo](CAMIPC.ToolAssemblies.ICamIpcComponentLibraryInfo.md)

### <a id="CAMIPC_ToolAssemblies_ICamIpcComponentLibraryManager_IndexOfPath_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> IndexOfPath\(string, ref TExecuteContext\)

```csharp
int IndexOfPath(string Path, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Path` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

