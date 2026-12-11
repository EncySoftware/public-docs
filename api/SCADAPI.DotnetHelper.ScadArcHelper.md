# <a id="SCADAPI_DotnetHelper_ScadArcHelper"></a> Class ScadArcHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

In-process SCAD editing. Call synchronously on the application main thread.
Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md). Reacquire objects after project reload.

```csharp
public static class ScadArcHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadArcHelper](SCADAPI.DotnetHelper.ScadArcHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadArcHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiArc__"></a> GetInfo\(ComWrapper<IScadApiArc\>\)

Read live geometry in plane-local coordinates. An undone/deleted arc reports an error.

```csharp
public static TScadApiArcInfo GetInfo(this ComWrapper<IScadApiArc> arc)
```

#### Parameters

`arc` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiArc](SCADAPI.Model.IScadApiArc.md)\>

#### Returns

 [TScadApiArcInfo](SCADAPI.Model.TScadApiArcInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadArcHelper_SetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiArc__System_Double_System_Double_System_Double_System_Double_System_Double_"></a> SetGeometry\(ComWrapper<IScadApiArc\>, double, double, double, double, double\)

Change geometry in one Undo step. Angles are radians; 0 &lt; abs(sweepAngle) &lt; 2*pi, positive counterclockwise. Requires an independent arc without links and no selection on its plane.

```csharp
public static void SetGeometry(this ComWrapper<IScadApiArc> arc, double centerX, double centerY, double radius, double startAngle, double sweepAngle)
```

#### Parameters

`arc` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiArc](SCADAPI.Model.IScadApiArc.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`sweepAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadArcHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiArc__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadApiArc\>, out TResultStatus\)

Return the operation status without throwing for API errors.

```csharp
public static TScadApiArcInfo TryGetInfo(this ComWrapper<IScadApiArc> arc, out TResultStatus status)
```

#### Parameters

`arc` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiArc](SCADAPI.Model.IScadApiArc.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiArcInfo](SCADAPI.Model.TScadApiArcInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadArcHelper_TrySetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiArc__System_Double_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetGeometry\(ComWrapper<IScadApiArc\>, double, double, double, double, double, out TResultStatus\)

Change geometry and return its status without throwing for API errors.

```csharp
public static void TrySetGeometry(this ComWrapper<IScadApiArc> arc, double centerX, double centerY, double radius, double startAngle, double sweepAngle, out TResultStatus status)
```

#### Parameters

`arc` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiArc](SCADAPI.Model.IScadApiArc.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`sweepAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

