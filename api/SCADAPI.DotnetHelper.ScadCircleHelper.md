# <a id="SCADAPI_DotnetHelper_ScadCircleHelper"></a> Class ScadCircleHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

In-process SCAD editing. Call synchronously on the application main thread.
Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md). Reacquire objects after project reload.

```csharp
public static class ScadCircleHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadCircleHelper](SCADAPI.DotnetHelper.ScadCircleHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadCircleHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiCircle__"></a> GetInfo\(ComWrapper<IScadApiCircle\>\)

Read live geometry in plane-local coordinates. An undone/deleted circle reports an error.

```csharp
public static TScadApiCircleInfo GetInfo(this ComWrapper<IScadApiCircle> circle)
```

#### Parameters

`circle` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiCircle](SCADAPI.Model.IScadApiCircle.md)\>

#### Returns

 [TScadApiCircleInfo](SCADAPI.Model.TScadApiCircleInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadCircleHelper_SetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiCircle__System_Double_System_Double_System_Double_"></a> SetGeometry\(ComWrapper<IScadApiCircle\>, double, double, double\)

Change geometry in one Undo step. Requires an independent circle without links and no selection on its plane.

```csharp
public static void SetGeometry(this ComWrapper<IScadApiCircle> circle, double centerX, double centerY, double radius)
```

#### Parameters

`circle` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiCircle](SCADAPI.Model.IScadApiCircle.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadCircleHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiCircle__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadApiCircle\>, out TResultStatus\)

Return the operation status without throwing for API errors.

```csharp
public static TScadApiCircleInfo TryGetInfo(this ComWrapper<IScadApiCircle> circle, out TResultStatus status)
```

#### Parameters

`circle` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiCircle](SCADAPI.Model.IScadApiCircle.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiCircleInfo](SCADAPI.Model.TScadApiCircleInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadCircleHelper_TrySetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiCircle__System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetGeometry\(ComWrapper<IScadApiCircle\>, double, double, double, out TResultStatus\)

Change geometry and return its status without throwing for API errors.

```csharp
public static void TrySetGeometry(this ComWrapper<IScadApiCircle> circle, double centerX, double centerY, double radius, out TResultStatus status)
```

#### Parameters

`circle` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiCircle](SCADAPI.Model.IScadApiCircle.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

