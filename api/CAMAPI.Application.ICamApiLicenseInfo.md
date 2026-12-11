# <a id="CAMAPI_Application_ICamApiLicenseInfo"></a> Interface ICamApiLicenseInfo

Namespace: [CAMAPI.Application](CAMAPI.Application.md)  
Assembly: CAMAPI.Application.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("96F41C7E-D5CE-45E7-8A8C-9699C5536E99")]
public interface ICamApiLicenseInfo
```

## Properties

### <a id="CAMAPI_Application_ICamApiLicenseInfo_DaysLeft"></a> DaysLeft

```csharp
int DaysLeft { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Application_ICamApiLicenseInfo_Edition"></a> Edition

```csharp
string Edition { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Application_ICamApiLicenseInfo_ExpirationDate"></a> ExpirationDate

```csharp
string ExpirationDate { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Application_ICamApiLicenseInfo_IsTrial"></a> IsTrial

```csharp
bool IsTrial { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

