# <a id="SCADAPI_DotnetHelper_ScadSplineHelper"></a> Class ScadSplineHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Operations on a live native point spline.

```csharp
public static class ScadSplineHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadSplineHelper](SCADAPI.DotnetHelper.ScadSplineHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadSplineHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpline__"></a> GetInfo\(ComWrapper<IScadApiSpline\>\)

```csharp
public static TScadApiSplineInfo GetInfo(this ComWrapper<IScadApiSpline> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpline](SCADAPI.Model.IScadApiSpline.md)\>

#### Returns

 [TScadApiSplineInfo](SCADAPI.Model.TScadApiSplineInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadSplineHelper_GetPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpline__System_Int32_"></a> GetPoint\(ComWrapper<IScadApiSpline\>, int\)

```csharp
public static TST2DPoint GetPoint(this ComWrapper<IScadApiSpline> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpline](SCADAPI.Model.IScadApiSpline.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

### <a id="SCADAPI_DotnetHelper_ScadSplineHelper_SetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpline__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSplineGeometry__System_Boolean_System_Double_System_Double_System_Double_"></a> SetGeometry\(ComWrapper<IScadApiSpline\>, ComWrapper<IScadApiSplineGeometry\>, bool, double, double, double\)

```csharp
public static void SetGeometry(this ComWrapper<IScadApiSpline> source, ComWrapper<IScadApiSplineGeometry> geometry, bool closed, double approximationTolerance, double inAngle, double outAngle)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpline](SCADAPI.Model.IScadApiSpline.md)\>

`geometry` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSplineGeometry](SCADAPI.Model.IScadApiSplineGeometry.md)\>

`closed` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`approximationTolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`inAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`outAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSplineHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpline__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadApiSpline\>, out TResultStatus\)

```csharp
public static TScadApiSplineInfo TryGetInfo(this ComWrapper<IScadApiSpline> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpline](SCADAPI.Model.IScadApiSpline.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiSplineInfo](SCADAPI.Model.TScadApiSplineInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadSplineHelper_TryGetPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpline__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetPoint\(ComWrapper<IScadApiSpline\>, int, out TResultStatus\)

```csharp
public static TST2DPoint TryGetPoint(this ComWrapper<IScadApiSpline> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpline](SCADAPI.Model.IScadApiSpline.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

### <a id="SCADAPI_DotnetHelper_ScadSplineHelper_TrySetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpline__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSplineGeometry__System_Boolean_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetGeometry\(ComWrapper<IScadApiSpline\>, ComWrapper<IScadApiSplineGeometry\>, bool, double, double, double, out TResultStatus\)

```csharp
public static void TrySetGeometry(this ComWrapper<IScadApiSpline> source, ComWrapper<IScadApiSplineGeometry> geometry, bool closed, double approximationTolerance, double inAngle, double outAngle, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpline](SCADAPI.Model.IScadApiSpline.md)\>

`geometry` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSplineGeometry](SCADAPI.Model.IScadApiSplineGeometry.md)\>

`closed` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`approximationTolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`inAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`outAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

