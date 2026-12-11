# <a id="SCADIPC_DotnetHelper_ScadIpcArcHelper"></a> Class ScadIpcArcHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcArc](SCADIPC.Model.IScadIpcArc.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcArcHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcArcHelper](SCADIPC.DotnetHelper.ScadIpcArcHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcArcHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcArc__"></a> GetInfo\(ComWrapper<IScadIpcArc\>\)

Read current geometry in plane-local coordinates.

```csharp
public static TScadApiArcInfo GetInfo(this ComWrapper<IScadIpcArc> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcArc](SCADIPC.Model.IScadIpcArc.md)\>

#### Returns

 [TScadApiArcInfo](SCADAPI.Model.TScadApiArcInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcArcHelper_SetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcArc__System_Double_System_Double_System_Double_System_Double_System_Double_"></a> SetGeometry\(ComWrapper<IScadIpcArc\>, double, double, double, double, double\)

Change geometry in one Undo step. Requires an independent object with no selection on its plane. Every native link of the arc (dimensions, constraints, dependents) follows the edit in the same Undo step, as an edit in the editor. Arc angles are radians; 0 &lt; abs(SweepAngle) &lt; 2*pi, positive counterclockwise.

```csharp
public static void SetGeometry(this ComWrapper<IScadIpcArc> source, double centerX, double centerY, double radius, double startAngle, double sweepAngle)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcArc](SCADIPC.Model.IScadIpcArc.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`sweepAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcArcHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcArc__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadIpcArc\>, out TResultStatus\)

```csharp
public static TScadApiArcInfo TryGetInfo(this ComWrapper<IScadIpcArc> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcArc](SCADIPC.Model.IScadIpcArc.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiArcInfo](SCADAPI.Model.TScadApiArcInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcArcHelper_TrySetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcArc__System_Double_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetGeometry\(ComWrapper<IScadIpcArc\>, double, double, double, double, double, out TResultStatus\)

```csharp
public static void TrySetGeometry(this ComWrapper<IScadIpcArc> source, double centerX, double centerY, double radius, double startAngle, double sweepAngle, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcArc](SCADIPC.Model.IScadIpcArc.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`sweepAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

