# <a id="CAMIPC_DotnetHelper_ModelFormerWithJobModeHelper"></a> Class ModelFormerWithJobModeHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelFormerWithJobMode](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithJobMode.md)

```csharp
public static class ModelFormerWithJobModeHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithJobModeHelper](CAMIPC.DotnetHelper.ModelFormerWithJobModeHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelFormerWithJobModeHelper_JobMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithJobMode__"></a> JobMode\(ComWrapper<ICamIpcModelFormerWithJobMode\>\)

Current drive mode of the job assignment

```csharp
public static TModelFormerJobMode JobMode(this ComWrapper<ICamIpcModelFormerWithJobMode> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithJobMode](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithJobMode.md)\>

#### Returns

 [TModelFormerJobMode](CAMAPI.ModelFormerTypes.TModelFormerJobMode.md)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithJobModeHelper_SetJobMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithJobMode__CAMAPI_ModelFormerTypes_TModelFormerJobMode_"></a> SetJobMode\(ComWrapper<ICamIpcModelFormerWithJobMode\>, TModelFormerJobMode\)

Set the drive mode. Clears the current job assignment, so call before adding curves.

```csharp
public static void SetJobMode(this ComWrapper<ICamIpcModelFormerWithJobMode> formerCom, TModelFormerJobMode value)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithJobMode](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithJobMode.md)\>

`value` [TModelFormerJobMode](CAMAPI.ModelFormerTypes.TModelFormerJobMode.md)

