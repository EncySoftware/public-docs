# <a id="CAMAPI_DotnetHelper_ProgressIndicatorHelper"></a> Class ProgressIndicatorHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper for creating a [ProgressIndicator](CAMAPI.DotnetHelper.ProgressIndicator.md).

```csharp
public static class ProgressIndicatorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ProgressIndicatorHelper](CAMAPI.DotnetHelper.ProgressIndicatorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ProgressIndicatorHelper_CreateProcessIndicator_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_String_"></a> CreateProcessIndicator\(ComWrapper<ICamApiApplicationMainForm\>, string\)

Create a controller for the native progress indicator. Call
[Show()](CAMAPI.DotnetHelper.ProgressIndicator.md#CAMAPI_DotnetHelper_ProgressIndicator_Show) on the result to occupy the status
bar, then push progress via SetPercent/SetCaption. Dispose it when done.

```csharp
public static ProgressIndicator CreateProcessIndicator(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, string caption)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ProgressIndicator](CAMAPI.DotnetHelper.ProgressIndicator.md)

