# <a id="SCADAPI_DotnetHelper_ScadChamferHelper"></a> Class ScadChamferHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Live chamfer features. Dispose wrappers and reacquire after drawing reload.

```csharp
public static class ScadChamferHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadChamferHelper](SCADAPI.DotnetHelper.ScadChamferHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadChamferHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiChamfer__"></a> GetInfo\(ComWrapper<IScadApiChamfer\>\)

Return the chamfer's current geometry and base object IDs.

```csharp
public static TScadApiCornerInfo GetInfo(this ComWrapper<IScadApiChamfer> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiChamfer](SCADAPI.Model.IScadApiChamfer.md)\>

#### Returns

 [TScadApiCornerInfo](SCADAPI.Model.TScadApiCornerInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadChamferHelper_SetSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiChamfer__System_Double_"></a> SetSize\(ComWrapper<IScadApiChamfer\>, double\)

Change the existing chamfer distance through native SCAD history.

```csharp
public static void SetSize(this ComWrapper<IScadApiChamfer> source, double size)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiChamfer](SCADAPI.Model.IScadApiChamfer.md)\>

`size` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadChamferHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiChamfer__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadApiChamfer\>, out TResultStatus\)

Return the chamfer snapshot and status without throwing for API errors.

```csharp
public static TScadApiCornerInfo TryGetInfo(this ComWrapper<IScadApiChamfer> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiChamfer](SCADAPI.Model.IScadApiChamfer.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiCornerInfo](SCADAPI.Model.TScadApiCornerInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadChamferHelper_TrySetSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiChamfer__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetSize\(ComWrapper<IScadApiChamfer\>, double, out TResultStatus\)

Change the size and return status without throwing for API errors.

```csharp
public static void TrySetSize(this ComWrapper<IScadApiChamfer> source, double size, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiChamfer](SCADAPI.Model.IScadApiChamfer.md)\>

`size` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

