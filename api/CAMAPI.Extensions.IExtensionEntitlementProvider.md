# <a id="CAMAPI_Extensions_IExtensionEntitlementProvider"></a> Interface IExtensionEntitlementProvider

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("62AFEED4-3421-4CFC-ACDC-CE5260C74423")]
public interface IExtensionEntitlementProvider
```

## Methods

### <a id="CAMAPI_Extensions_IExtensionEntitlementProvider_CheckContainer_System_String_System_Double__"></a> CheckContainer\(string, out double\)

```csharp
TExtensionEntitlementStatus CheckContainer(string ContainerGuid, out double ExpiresAt)
```

#### Parameters

`ContainerGuid` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExpiresAt` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [TExtensionEntitlementStatus](CAMAPI.Extensions.TExtensionEntitlementStatus.md)

### <a id="CAMAPI_Extensions_IExtensionEntitlementProvider_GetCompanyID"></a> GetCompanyID\(\)

```csharp
int GetCompanyID()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Extensions_IExtensionEntitlementProvider_GetLicenseID"></a> GetLicenseID\(\)

```csharp
int GetLicenseID()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Extensions_IExtensionEntitlementProvider_HasContainer_System_String_"></a> HasContainer\(string\)

```csharp
bool HasContainer(string ContainerGuid)
```

#### Parameters

`ContainerGuid` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

