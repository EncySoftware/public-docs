# <a id="SCADIPC_DotnetHelper_ScadIpcSplineHelper"></a> Class ScadIpcSplineHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcSpline](SCADIPC.Model.IScadIpcSpline.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcSplineHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcSplineHelper](SCADIPC.DotnetHelper.ScadIpcSplineHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcSplineHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpline__"></a> GetInfo\(ComWrapper<IScadIpcSpline\>\)

```csharp
public static TScadApiSplineInfo GetInfo(this ComWrapper<IScadIpcSpline> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpline](SCADIPC.Model.IScadIpcSpline.md)\>

#### Returns

 [TScadApiSplineInfo](SCADAPI.Model.TScadApiSplineInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcSplineHelper_GetPoint_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpline__System_Int32_"></a> GetPoint\(ComWrapper<IScadIpcSpline\>, int\)

Read a copied control point in plane-local XY, in model units.

```csharp
public static TST2DPoint GetPoint(this ComWrapper<IScadIpcSpline> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpline](SCADIPC.Model.IScadIpcSpline.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcSplineHelper_SetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpline__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSplineGeometry__System_Boolean_System_Double_System_Double_System_Double_"></a> SetGeometry\(ComWrapper<IScadIpcSpline\>, ComWrapper<IScadIpcSplineGeometry\>?, bool, double, double, double\)

```csharp
public static void SetGeometry(this ComWrapper<IScadIpcSpline> source, ComWrapper<IScadIpcSplineGeometry>? geometry, bool closed, double approximationTolerance, double inAngle, double outAngle)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpline](SCADIPC.Model.IScadIpcSpline.md)\>

`geometry` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSplineGeometry](SCADIPC.Model.IScadIpcSplineGeometry.md)\>?

`closed` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`approximationTolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`inAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`outAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcSplineHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpline__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadIpcSpline\>, out TResultStatus\)

```csharp
public static TScadApiSplineInfo TryGetInfo(this ComWrapper<IScadIpcSpline> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpline](SCADIPC.Model.IScadIpcSpline.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiSplineInfo](SCADAPI.Model.TScadApiSplineInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcSplineHelper_TryGetPoint_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpline__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetPoint\(ComWrapper<IScadIpcSpline\>, int, out TResultStatus\)

```csharp
public static TST2DPoint TryGetPoint(this ComWrapper<IScadIpcSpline> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpline](SCADIPC.Model.IScadIpcSpline.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcSplineHelper_TrySetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpline__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSplineGeometry__System_Boolean_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetGeometry\(ComWrapper<IScadIpcSpline\>, ComWrapper<IScadIpcSplineGeometry\>?, bool, double, double, double, out TResultStatus\)

```csharp
public static void TrySetGeometry(this ComWrapper<IScadIpcSpline> source, ComWrapper<IScadIpcSplineGeometry>? geometry, bool closed, double approximationTolerance, double inAngle, double outAngle, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpline](SCADIPC.Model.IScadIpcSpline.md)\>

`geometry` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSplineGeometry](SCADIPC.Model.IScadIpcSplineGeometry.md)\>?

`closed` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`approximationTolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`inAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`outAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

