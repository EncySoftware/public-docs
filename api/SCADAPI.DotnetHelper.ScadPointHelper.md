# <a id="SCADAPI_DotnetHelper_ScadPointHelper"></a> Class ScadPointHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

In-process SCAD editing. Call synchronously on the application main thread.
Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md). Reacquire objects after project reload.

```csharp
public static class ScadPointHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadPointHelper](SCADAPI.DotnetHelper.ScadPointHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadPointHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPoint__"></a> GetInfo\(ComWrapper<IScadApiPoint\>\)

Read live geometry in plane-local coordinates. An undone/deleted point reports an error.

```csharp
public static TScadApiPointInfo GetInfo(this ComWrapper<IScadApiPoint> point)
```

#### Parameters

`point` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPoint](SCADAPI.Model.IScadApiPoint.md)\>

#### Returns

 [TScadApiPointInfo](SCADAPI.Model.TScadApiPointInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadPointHelper_SetPosition_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPoint__System_Double_System_Double_"></a> SetPosition\(ComWrapper<IScadApiPoint\>, double, double\)

Change geometry in one Undo step. Requires an independent point without links and no selection on its plane.

```csharp
public static void SetPosition(this ComWrapper<IScadApiPoint> point, double x, double y)
```

#### Parameters

`point` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPoint](SCADAPI.Model.IScadApiPoint.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadPointHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPoint__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadApiPoint\>, out TResultStatus\)

Return the operation status without throwing for API errors.

```csharp
public static TScadApiPointInfo TryGetInfo(this ComWrapper<IScadApiPoint> point, out TResultStatus status)
```

#### Parameters

`point` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPoint](SCADAPI.Model.IScadApiPoint.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiPointInfo](SCADAPI.Model.TScadApiPointInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadPointHelper_TrySetPosition_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPoint__System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetPosition\(ComWrapper<IScadApiPoint\>, double, double, out TResultStatus\)

Change geometry and return its status without throwing for API errors.

```csharp
public static void TrySetPosition(this ComWrapper<IScadApiPoint> point, double x, double y, out TResultStatus status)
```

#### Parameters

`point` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPoint](SCADAPI.Model.IScadApiPoint.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

