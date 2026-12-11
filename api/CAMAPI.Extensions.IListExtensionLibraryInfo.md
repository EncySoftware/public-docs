# <a id="CAMAPI_Extensions_IListExtensionLibraryInfo"></a> Interface IListExtensionLibraryInfo

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("ABD5F1B2-A259-4921-BC24-9ED688F507B6")]
public interface IListExtensionLibraryInfo
```

## Methods

### <a id="CAMAPI_Extensions_IListExtensionLibraryInfo_Add_CAMAPI_Extensions_IExtensionLibraryInfo_"></a> Add\(IExtensionLibraryInfo\)

```csharp
void Add(IExtensionLibraryInfo Info)
```

#### Parameters

`Info` [IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)

### <a id="CAMAPI_Extensions_IListExtensionLibraryInfo_Count"></a> Count\(\)

```csharp
int Count()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Extensions_IListExtensionLibraryInfo_Get_System_Int32_"></a> Get\(int\)

```csharp
IExtensionLibraryInfo Get(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)

### <a id="CAMAPI_Extensions_IListExtensionLibraryInfo_Remove_CAMAPI_Extensions_IExtensionLibraryInfo_"></a> Remove\(IExtensionLibraryInfo\)

```csharp
void Remove(IExtensionLibraryInfo Info)
```

#### Parameters

`Info` [IExtensionLibraryInfo](CAMAPI.Extensions.IExtensionLibraryInfo.md)

### <a id="CAMAPI_Extensions_IListExtensionLibraryInfo_RemoveAt_System_Int32_"></a> RemoveAt\(int\)

```csharp
void RemoveAt(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

