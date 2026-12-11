# <a id="CAMAPI_Extensions_IListExtension"></a> Interface IListExtension

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[Guid("F88C243B-C2A3-48DC-9423-01365CBDF00F")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IListExtension
```

## Methods

### <a id="CAMAPI_Extensions_IListExtension_Add_CAMAPI_Extensions_IExtension_"></a> Add\(IExtension\)

```csharp
void Add(IExtension extension)
```

#### Parameters

`extension` [IExtension](CAMAPI.Extensions.IExtension.md)

### <a id="CAMAPI_Extensions_IListExtension_Count"></a> Count\(\)

```csharp
int Count()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Extensions_IListExtension_Get_System_Int32_"></a> Get\(int\)

```csharp
IExtension Get(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [IExtension](CAMAPI.Extensions.IExtension.md)

### <a id="CAMAPI_Extensions_IListExtension_Remove_CAMAPI_Extensions_IExtension_"></a> Remove\(IExtension\)

```csharp
void Remove(IExtension extension)
```

#### Parameters

`extension` [IExtension](CAMAPI.Extensions.IExtension.md)

### <a id="CAMAPI_Extensions_IListExtension_RemoveAt_System_Int32_"></a> RemoveAt\(int\)

```csharp
void RemoveAt(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

