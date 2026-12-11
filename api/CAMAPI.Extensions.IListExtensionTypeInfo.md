# <a id="CAMAPI_Extensions_IListExtensionTypeInfo"></a> Interface IListExtensionTypeInfo

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[Guid("BA52790D-83F2-450B-85DE-DE1F86BBC0B8")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IListExtensionTypeInfo
```

## Methods

### <a id="CAMAPI_Extensions_IListExtensionTypeInfo_Add_CAMAPI_Extensions_IExtensionTypeInfo_"></a> Add\(IExtensionTypeInfo\)

```csharp
void Add(IExtensionTypeInfo extension)
```

#### Parameters

`extension` [IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)

### <a id="CAMAPI_Extensions_IListExtensionTypeInfo_Count"></a> Count\(\)

```csharp
int Count()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Extensions_IListExtensionTypeInfo_Get_System_Int32_"></a> Get\(int\)

```csharp
IExtensionTypeInfo Get(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)

### <a id="CAMAPI_Extensions_IListExtensionTypeInfo_Remove_CAMAPI_Extensions_IExtensionTypeInfo_"></a> Remove\(IExtensionTypeInfo\)

```csharp
void Remove(IExtensionTypeInfo extension)
```

#### Parameters

`extension` [IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)

### <a id="CAMAPI_Extensions_IListExtensionTypeInfo_RemoveAt_System_Int32_"></a> RemoveAt\(int\)

```csharp
void RemoveAt(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

