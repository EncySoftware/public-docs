# <a id="CAMIPC_DotnetHelper_CamApiApplicationHelper"></a> Class CamApiApplicationHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamApiApplication](CAMAPI.Application.ICamApiApplication.md) that give CAMIPC objects

```csharp
public static class CamApiApplicationHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CamApiApplicationHelper](CAMIPC.DotnetHelper.CamApiApplicationHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_CamApiApplicationHelper_GetPrime_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> GetPrime\(ComWrapper<ICamApiApplication\>\)

Prime of the application: the window of CAM that holds the tab of this application. Its
<code>ShowApplication(Environment.ProcessId)</code> shows the tab of this application in place of the start page or of
another tab. Throws when the application runs without prime

```csharp
public static ComWrapper<ICamIpcPrimeViewModel> GetPrime(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcPrimeViewModel.md)\>

### <a id="CAMIPC_DotnetHelper_CamApiApplicationHelper_TryGetPrime_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetPrime\(ComWrapper<ICamApiApplication\>, out TResultStatus\)

Prime of the application, see [GetPrime(ComWrapper\<ICamApiApplication\>)](CAMIPC.DotnetHelper.CamApiApplicationHelper.md#CAMIPC_DotnetHelper_CamApiApplicationHelper_GetPrime_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__). Null, and rsError in the status, when the application runs
without prime

```csharp
public static ComWrapper<ICamIpcPrimeViewModel>? TryGetPrime(this ComWrapper<ICamApiApplication> appCom, out TResultStatus status)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcPrimeViewModel.md)\>?

