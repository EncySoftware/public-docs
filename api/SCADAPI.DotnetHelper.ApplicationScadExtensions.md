# <a id="SCADAPI_DotnetHelper_ApplicationScadExtensions"></a> Class ApplicationScadExtensions

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Application entry point for SCAD UI services.

```csharp
public static class ApplicationScadExtensions
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ApplicationScadExtensions](SCADAPI.DotnetHelper.ApplicationScadExtensions.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ApplicationScadExtensions_GetScadUi_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> GetScadUi\(ComWrapper<ICamApiApplication\>\)

Obtain UI services. Dispose the wrapper when finished.

```csharp
public static ComWrapper<IScadApiUi> GetScadUi(this ComWrapper<ICamApiApplication> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

### <a id="SCADAPI_DotnetHelper_ApplicationScadExtensions_TryGetScadUi_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetScadUi\(ComWrapper<ICamApiApplication\>, out TResultStatus\)

Obtain UI services and return the operation status.

```csharp
public static ComWrapper<IScadApiUi> TryGetScadUi(this ComWrapper<ICamApiApplication> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

