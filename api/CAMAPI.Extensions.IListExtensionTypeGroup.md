# <a id="CAMAPI_Extensions_IListExtensionTypeGroup"></a> Interface IListExtensionTypeGroup

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("B9503309-EC6F-4C54-A1BF-6C0B42A57C72")]
public interface IListExtensionTypeGroup
```

## Methods

### <a id="CAMAPI_Extensions_IListExtensionTypeGroup_Add_CAMAPI_Extensions_IExtensionTypeGroup_"></a> Add\(IExtensionTypeGroup\)

```csharp
void Add(IExtensionTypeGroup Group)
```

#### Parameters

`Group` [IExtensionTypeGroup](CAMAPI.Extensions.IExtensionTypeGroup.md)

### <a id="CAMAPI_Extensions_IListExtensionTypeGroup_Count"></a> Count\(\)

```csharp
int Count()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Extensions_IListExtensionTypeGroup_Get_System_Int32_"></a> Get\(int\)

```csharp
IExtensionTypeGroup Get(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [IExtensionTypeGroup](CAMAPI.Extensions.IExtensionTypeGroup.md)

### <a id="CAMAPI_Extensions_IListExtensionTypeGroup_Remove_CAMAPI_Extensions_IExtensionTypeGroup_"></a> Remove\(IExtensionTypeGroup\)

```csharp
void Remove(IExtensionTypeGroup Group)
```

#### Parameters

`Group` [IExtensionTypeGroup](CAMAPI.Extensions.IExtensionTypeGroup.md)

### <a id="CAMAPI_Extensions_IListExtensionTypeGroup_RemoveAt_System_Int32_"></a> RemoveAt\(int\)

```csharp
void RemoveAt(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

