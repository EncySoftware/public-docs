# <a id="CAMIPC_ExtensionManager_IIpcListExtensionTypeGroup"></a> Interface IIpcListExtensionTypeGroup

Namespace: [CAMIPC.ExtensionManager](CAMIPC.ExtensionManager.md)  
Assembly: CAMIPC.ExtensionManager.dll  

```csharp
[Guid("C8833F3C-45AB-49DE-8A9F-85A0E5CEBD84")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IIpcListExtensionTypeGroup
```

## Methods

### <a id="CAMIPC_ExtensionManager_IIpcListExtensionTypeGroup_Add_CAMIPC_ExtensionManager_IIpcExtensionTypeGroup_"></a> Add\(IIpcExtensionTypeGroup\)

```csharp
void Add(IIpcExtensionTypeGroup Group)
```

#### Parameters

`Group` [IIpcExtensionTypeGroup](CAMIPC.ExtensionManager.IIpcExtensionTypeGroup.md)

### <a id="CAMIPC_ExtensionManager_IIpcListExtensionTypeGroup_Count"></a> Count\(\)

```csharp
int Count()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ExtensionManager_IIpcListExtensionTypeGroup_Get_System_Int32_"></a> Get\(int\)

```csharp
IIpcExtensionTypeGroup Get(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [IIpcExtensionTypeGroup](CAMIPC.ExtensionManager.IIpcExtensionTypeGroup.md)

### <a id="CAMIPC_ExtensionManager_IIpcListExtensionTypeGroup_Remove_CAMIPC_ExtensionManager_IIpcExtensionTypeGroup_"></a> Remove\(IIpcExtensionTypeGroup\)

```csharp
void Remove(IIpcExtensionTypeGroup Group)
```

#### Parameters

`Group` [IIpcExtensionTypeGroup](CAMIPC.ExtensionManager.IIpcExtensionTypeGroup.md)

### <a id="CAMIPC_ExtensionManager_IIpcListExtensionTypeGroup_RemoveAt_System_Int32_"></a> RemoveAt\(int\)

```csharp
void RemoveAt(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

