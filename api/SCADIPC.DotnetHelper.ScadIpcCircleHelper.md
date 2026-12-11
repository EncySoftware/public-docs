# <a id="SCADIPC_DotnetHelper_ScadIpcCircleHelper"></a> Class ScadIpcCircleHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcCircle](SCADIPC.Model.IScadIpcCircle.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcCircleHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcCircleHelper](SCADIPC.DotnetHelper.ScadIpcCircleHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcCircleHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcCircle__"></a> GetInfo\(ComWrapper<IScadIpcCircle\>\)

Read current geometry in plane-local coordinates.

```csharp
public static TScadApiCircleInfo GetInfo(this ComWrapper<IScadIpcCircle> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcCircle](SCADIPC.Model.IScadIpcCircle.md)\>

#### Returns

 [TScadApiCircleInfo](SCADAPI.Model.TScadApiCircleInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcCircleHelper_SetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcCircle__System_Double_System_Double_System_Double_"></a> SetGeometry\(ComWrapper<IScadIpcCircle\>, double, double, double\)

Change geometry in one Undo step. Every native link of the circle (dimensions, constraints, dependents) follows the edit in the same step, as an edit in the editor; selection is rejected.

```csharp
public static void SetGeometry(this ComWrapper<IScadIpcCircle> source, double centerX, double centerY, double radius)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcCircle](SCADIPC.Model.IScadIpcCircle.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcCircleHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcCircle__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadIpcCircle\>, out TResultStatus\)

```csharp
public static TScadApiCircleInfo TryGetInfo(this ComWrapper<IScadIpcCircle> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcCircle](SCADIPC.Model.IScadIpcCircle.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiCircleInfo](SCADAPI.Model.TScadApiCircleInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcCircleHelper_TrySetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcCircle__System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetGeometry\(ComWrapper<IScadIpcCircle\>, double, double, double, out TResultStatus\)

```csharp
public static void TrySetGeometry(this ComWrapper<IScadIpcCircle> source, double centerX, double centerY, double radius, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcCircle](SCADIPC.Model.IScadIpcCircle.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

