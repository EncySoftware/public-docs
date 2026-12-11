# <a id="CAMIPC_ExtensionManager_IIpcListExtension"></a> Interface IIpcListExtension

Namespace: [CAMIPC.ExtensionManager](CAMIPC.ExtensionManager.md)  
Assembly: CAMIPC.ExtensionManager.dll  

```csharp
[Guid("2E0FA241-A545-47A1-998D-B8903A9DEB36")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IIpcListExtension
```

## Methods

### <a id="CAMIPC_ExtensionManager_IIpcListExtension_Add_CAMIPC_ExtensionManager_IIpcExtension_"></a> Add\(IIpcExtension\)

```csharp
void Add(IIpcExtension extension)
```

#### Parameters

`extension` [IIpcExtension](CAMIPC.ExtensionManager.IIpcExtension.md)

### <a id="CAMIPC_ExtensionManager_IIpcListExtension_Count"></a> Count\(\)

```csharp
int Count()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ExtensionManager_IIpcListExtension_Get_System_Int32_"></a> Get\(int\)

```csharp
IIpcExtension Get(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [IIpcExtension](CAMIPC.ExtensionManager.IIpcExtension.md)

### <a id="CAMIPC_ExtensionManager_IIpcListExtension_Remove_CAMIPC_ExtensionManager_IIpcExtension_"></a> Remove\(IIpcExtension\)

```csharp
void Remove(IIpcExtension extension)
```

#### Parameters

`extension` [IIpcExtension](CAMIPC.ExtensionManager.IIpcExtension.md)

### <a id="CAMIPC_ExtensionManager_IIpcListExtension_RemoveAt_System_Int32_"></a> RemoveAt\(int\)

```csharp
void RemoveAt(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

