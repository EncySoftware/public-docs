# <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersionList"></a> Interface ICamIpcExtensionVersionList

Namespace: [CAMIPC.ExtensionManager](CAMIPC.ExtensionManager.md)  
Assembly: CAMIPC.ExtensionManager.dll  

```csharp
[Guid("A54F629D-5F4F-4C21-996D-04434617B6B0")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcExtensionVersionList
```

## Methods

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersionList_Add_CAMIPC_ExtensionManager_ICamIpcExtensionVersion_CAMIPC_ExecuteContext_TExecuteContext__"></a> Add\(ICamIpcExtensionVersion, ref TExecuteContext\)

```csharp
void Add(ICamIpcExtensionVersion Version, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Version` [ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersionList_GetCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCount\(ref TExecuteContext\)

```csharp
int GetCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersionList_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersionList_GetItem_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetItem\(int, ref TExecuteContext\)

```csharp
ICamIpcExtensionVersion GetItem(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersionList_GetStoreLink_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetStoreLink\(ref TExecuteContext\)

```csharp
string GetStoreLink(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersionList_SetStoreLink_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetStoreLink\(string, ref TExecuteContext\)

```csharp
void SetStoreLink(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

