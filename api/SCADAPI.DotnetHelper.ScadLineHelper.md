# <a id="SCADAPI_DotnetHelper_ScadLineHelper"></a> Class ScadLineHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

In-process SCAD editing. Call synchronously on the application main thread.
Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md). Reacquire objects after project reload.

```csharp
public static class ScadLineHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadLineHelper](SCADAPI.DotnetHelper.ScadLineHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadLineHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLine__"></a> GetInfo\(ComWrapper<IScadApiLine\>\)

Read live endpoints. An undone/deleted line reports an error.

```csharp
public static TScadApiLineInfo GetInfo(this ComWrapper<IScadApiLine> line)
```

#### Parameters

`line` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLine](SCADAPI.Model.IScadApiLine.md)\>

#### Returns

 [TScadApiLineInfo](SCADAPI.Model.TScadApiLineInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadLineHelper_SetEndpoints_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLine__System_Double_System_Double_System_Double_System_Double_"></a> SetEndpoints\(ComWrapper<IScadApiLine\>, double, double, double, double\)

Change both endpoints in one Undo step. Requires an independent line without links and no selection on its plane.

```csharp
public static void SetEndpoints(this ComWrapper<IScadApiLine> line, double x1, double y1, double x2, double y2)
```

#### Parameters

`line` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLine](SCADAPI.Model.IScadApiLine.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadLineHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLine__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadApiLine\>, out TResultStatus\)

```csharp
public static TScadApiLineInfo TryGetInfo(this ComWrapper<IScadApiLine> line, out TResultStatus status)
```

#### Parameters

`line` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLine](SCADAPI.Model.IScadApiLine.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiLineInfo](SCADAPI.Model.TScadApiLineInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadLineHelper_TrySetEndpoints_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLine__System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetEndpoints\(ComWrapper<IScadApiLine\>, double, double, double, double, out TResultStatus\)

```csharp
public static void TrySetEndpoints(this ComWrapper<IScadApiLine> line, double x1, double y1, double x2, double y2, out TResultStatus status)
```

#### Parameters

`line` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLine](SCADAPI.Model.IScadApiLine.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

