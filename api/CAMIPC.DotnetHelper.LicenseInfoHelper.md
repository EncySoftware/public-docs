# <a id="CAMIPC_DotnetHelper_LicenseInfoHelper"></a> Class LicenseInfoHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcLicenseInfo](CAMIPC.Application.ICamIpcLicenseInfo.md)

```csharp
public static class LicenseInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LicenseInfoHelper](CAMIPC.DotnetHelper.LicenseInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_LicenseInfoHelper_DaysLeft_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcLicenseInfo__"></a> DaysLeft\(ComWrapper<ICamIpcLicenseInfo\>\)

Days left before the license stops working, the same remaining time the version window shows; -1 when the
license has no time limit, or while the term has not yet come from the server for an account license

```csharp
public static int DaysLeft(this ComWrapper<ICamIpcLicenseInfo> licenseCom)
```

#### Parameters

`licenseCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLicenseInfo](CAMIPC.Application.ICamIpcLicenseInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_LicenseInfoHelper_Edition_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcLicenseInfo__"></a> Edition\(ComWrapper<ICamIpcLicenseInfo\>\)

Name of the edition to show the user, for example "5X", "Lathe" or "Robot". For a Practik distribution it is the
base edition, not the "Practik" name the version window shows. For display only: it may be localized, so do not
branch on it. Empty when CAM application runs without a valid license

```csharp
public static string Edition(this ComWrapper<ICamIpcLicenseInfo> licenseCom)
```

#### Parameters

`licenseCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLicenseInfo](CAMIPC.Application.ICamIpcLicenseInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_LicenseInfoHelper_ExpirationDate_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcLicenseInfo__"></a> ExpirationDate\(ComWrapper<ICamIpcLicenseInfo\>\)

Day the license stops being valid as "YYYY-MM-DD"; empty when the license is perpetual

```csharp
public static string ExpirationDate(this ComWrapper<ICamIpcLicenseInfo> licenseCom)
```

#### Parameters

`licenseCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLicenseInfo](CAMIPC.Application.ICamIpcLicenseInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_LicenseInfoHelper_IsTrial_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcLicenseInfo__"></a> IsTrial\(ComWrapper<ICamIpcLicenseInfo\>\)

The license is a trial one, with a term after which it stops working

```csharp
public static bool IsTrial(this ComWrapper<ICamIpcLicenseInfo> licenseCom)
```

#### Parameters

`licenseCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLicenseInfo](CAMIPC.Application.ICamIpcLicenseInfo.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

