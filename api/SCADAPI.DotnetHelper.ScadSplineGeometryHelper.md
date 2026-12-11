# <a id="SCADAPI_DotnetHelper_ScadSplineGeometryHelper"></a> Class ScadSplineGeometryHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Detached control-point buffer for a SCAD point spline.

```csharp
public static class ScadSplineGeometryHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadSplineGeometryHelper](SCADAPI.DotnetHelper.ScadSplineGeometryHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadSplineGeometryHelper_AddPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSplineGeometry__System_Double_System_Double_"></a> AddPoint\(ComWrapper<IScadApiSplineGeometry\>, double, double\)

```csharp
public static void AddPoint(this ComWrapper<IScadApiSplineGeometry> source, double x, double y)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSplineGeometry](SCADAPI.Model.IScadApiSplineGeometry.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSplineGeometryHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSplineGeometry__"></a> Clear\(ComWrapper<IScadApiSplineGeometry\>\)

```csharp
public static void Clear(this ComWrapper<IScadApiSplineGeometry> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSplineGeometry](SCADAPI.Model.IScadApiSplineGeometry.md)\>

### <a id="SCADAPI_DotnetHelper_ScadSplineGeometryHelper_GetCount_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSplineGeometry__"></a> GetCount\(ComWrapper<IScadApiSplineGeometry\>\)

```csharp
public static int GetCount(this ComWrapper<IScadApiSplineGeometry> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSplineGeometry](SCADAPI.Model.IScadApiSplineGeometry.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadSplineGeometryHelper_GetPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSplineGeometry__System_Int32_"></a> GetPoint\(ComWrapper<IScadApiSplineGeometry\>, int\)

```csharp
public static TST2DPoint GetPoint(this ComWrapper<IScadApiSplineGeometry> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSplineGeometry](SCADAPI.Model.IScadApiSplineGeometry.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

### <a id="SCADAPI_DotnetHelper_ScadSplineGeometryHelper_TryAddPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSplineGeometry__System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddPoint\(ComWrapper<IScadApiSplineGeometry\>, double, double, out TResultStatus\)

```csharp
public static void TryAddPoint(this ComWrapper<IScadApiSplineGeometry> source, double x, double y, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSplineGeometry](SCADAPI.Model.IScadApiSplineGeometry.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadSplineGeometryHelper_TryClear_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSplineGeometry__CAMAPI_ResultStatus_TResultStatus__"></a> TryClear\(ComWrapper<IScadApiSplineGeometry\>, out TResultStatus\)

```csharp
public static void TryClear(this ComWrapper<IScadApiSplineGeometry> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSplineGeometry](SCADAPI.Model.IScadApiSplineGeometry.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadSplineGeometryHelper_TryGetCount_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSplineGeometry__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetCount\(ComWrapper<IScadApiSplineGeometry\>, out TResultStatus\)

```csharp
public static int TryGetCount(this ComWrapper<IScadApiSplineGeometry> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSplineGeometry](SCADAPI.Model.IScadApiSplineGeometry.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadSplineGeometryHelper_TryGetPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSplineGeometry__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetPoint\(ComWrapper<IScadApiSplineGeometry\>, int, out TResultStatus\)

```csharp
public static TST2DPoint TryGetPoint(this ComWrapper<IScadApiSplineGeometry> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSplineGeometry](SCADAPI.Model.IScadApiSplineGeometry.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

