# <a id="CAMIPC_ExtensionManager_IIpcListExtensionLibraryInfo"></a> Interface IIpcListExtensionLibraryInfo

Namespace: [CAMIPC.ExtensionManager](CAMIPC.ExtensionManager.md)  
Assembly: CAMIPC.ExtensionManager.dll  

```csharp
[Guid("C9CDB847-F627-4D67-8589-A95E2AD4B682")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IIpcListExtensionLibraryInfo
```

## Methods

### <a id="CAMIPC_ExtensionManager_IIpcListExtensionLibraryInfo_Add_CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo_"></a> Add\(IIpcExtensionLibraryInfo\)

```csharp
void Add(IIpcExtensionLibraryInfo extension)
```

#### Parameters

`extension` [IIpcExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcExtensionLibraryInfo.md)

### <a id="CAMIPC_ExtensionManager_IIpcListExtensionLibraryInfo_Count"></a> Count\(\)

```csharp
int Count()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ExtensionManager_IIpcListExtensionLibraryInfo_Get_System_Int32_"></a> Get\(int\)

```csharp
IIpcExtensionLibraryInfo Get(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [IIpcExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcExtensionLibraryInfo.md)

### <a id="CAMIPC_ExtensionManager_IIpcListExtensionLibraryInfo_Remove_CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo_"></a> Remove\(IIpcExtensionLibraryInfo\)

```csharp
void Remove(IIpcExtensionLibraryInfo extension)
```

#### Parameters

`extension` [IIpcExtensionLibraryInfo](CAMIPC.ExtensionManager.IIpcExtensionLibraryInfo.md)

### <a id="CAMIPC_ExtensionManager_IIpcListExtensionLibraryInfo_RemoveAt_System_Int32_"></a> RemoveAt\(int\)

```csharp
void RemoveAt(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

