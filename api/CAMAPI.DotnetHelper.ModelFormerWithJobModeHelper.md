# <a id="CAMAPI_DotnetHelper_ModelFormerWithJobModeHelper"></a> Class ModelFormerWithJobModeHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerWithJobMode](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithJobMode.md)

```csharp
public static class ModelFormerWithJobModeHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithJobModeHelper](CAMAPI.DotnetHelper.ModelFormerWithJobModeHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerWithJobModeHelper_JobMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithJobMode__"></a> JobMode\(ComWrapper<ICamApiModelFormerWithJobMode\>\)

Current drive mode of the job assignment

```csharp
public static TModelFormerJobMode JobMode(this ComWrapper<ICamApiModelFormerWithJobMode> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithJobMode](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithJobMode.md)\>

#### Returns

 [TModelFormerJobMode](CAMAPI.ModelFormerTypes.TModelFormerJobMode.md)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithJobModeHelper_SetJobMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithJobMode__CAMAPI_ModelFormerTypes_TModelFormerJobMode_"></a> SetJobMode\(ComWrapper<ICamApiModelFormerWithJobMode\>, TModelFormerJobMode\)

Set the drive mode. Clears the current job assignment, so call before adding curves.

```csharp
public static void SetJobMode(this ComWrapper<ICamApiModelFormerWithJobMode> formerCom, TModelFormerJobMode value)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithJobMode](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithJobMode.md)\>

`value` [TModelFormerJobMode](CAMAPI.ModelFormerTypes.TModelFormerJobMode.md)

