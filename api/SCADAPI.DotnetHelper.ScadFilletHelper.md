# <a id="SCADAPI_DotnetHelper_ScadFilletHelper"></a> Class ScadFilletHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Live fillet features. Dispose wrappers and reacquire after drawing reload.

```csharp
public static class ScadFilletHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadFilletHelper](SCADAPI.DotnetHelper.ScadFilletHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadFilletHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiFillet__"></a> GetInfo\(ComWrapper<IScadApiFillet\>\)

Return the fillet's current geometry and base object IDs.

```csharp
public static TScadApiCornerInfo GetInfo(this ComWrapper<IScadApiFillet> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiFillet](SCADAPI.Model.IScadApiFillet.md)\>

#### Returns

 [TScadApiCornerInfo](SCADAPI.Model.TScadApiCornerInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadFilletHelper_SetSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiFillet__System_Double_"></a> SetSize\(ComWrapper<IScadApiFillet\>, double\)

Change the existing fillet radius through native SCAD history.

```csharp
public static void SetSize(this ComWrapper<IScadApiFillet> source, double size)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiFillet](SCADAPI.Model.IScadApiFillet.md)\>

`size` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadFilletHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiFillet__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadApiFillet\>, out TResultStatus\)

Return the fillet snapshot and status without throwing for API errors.

```csharp
public static TScadApiCornerInfo TryGetInfo(this ComWrapper<IScadApiFillet> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiFillet](SCADAPI.Model.IScadApiFillet.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiCornerInfo](SCADAPI.Model.TScadApiCornerInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadFilletHelper_TrySetSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiFillet__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetSize\(ComWrapper<IScadApiFillet\>, double, out TResultStatus\)

Change the size and return status without throwing for API errors.

```csharp
public static void TrySetSize(this ComWrapper<IScadApiFillet> source, double size, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiFillet](SCADAPI.Model.IScadApiFillet.md)\>

`size` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

