# <a id="CAMIPC_ExtensionManager_IIpcListExtensionTypeInfo"></a> Interface IIpcListExtensionTypeInfo

Namespace: [CAMIPC.ExtensionManager](CAMIPC.ExtensionManager.md)  
Assembly: CAMIPC.ExtensionManager.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("84833F3C-45AB-49DE-8A9F-85A0E5CEBCC8")]
public interface IIpcListExtensionTypeInfo
```

## Methods

### <a id="CAMIPC_ExtensionManager_IIpcListExtensionTypeInfo_Add_CAMIPC_ExtensionManager_IIpcExtensionTypeInfo_"></a> Add\(IIpcExtensionTypeInfo\)

```csharp
void Add(IIpcExtensionTypeInfo extension)
```

#### Parameters

`extension` [IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)

### <a id="CAMIPC_ExtensionManager_IIpcListExtensionTypeInfo_Count"></a> Count\(\)

```csharp
int Count()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ExtensionManager_IIpcListExtensionTypeInfo_Get_System_Int32_"></a> Get\(int\)

```csharp
IIpcExtensionTypeInfo Get(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)

### <a id="CAMIPC_ExtensionManager_IIpcListExtensionTypeInfo_Remove_CAMIPC_ExtensionManager_IIpcExtensionTypeInfo_"></a> Remove\(IIpcExtensionTypeInfo\)

```csharp
void Remove(IIpcExtensionTypeInfo extension)
```

#### Parameters

`extension` [IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)

### <a id="CAMIPC_ExtensionManager_IIpcListExtensionTypeInfo_RemoveAt_System_Int32_"></a> RemoveAt\(int\)

```csharp
void RemoveAt(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

