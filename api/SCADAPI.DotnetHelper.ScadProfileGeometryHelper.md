# <a id="SCADAPI_DotnetHelper_ScadProfileGeometryHelper"></a> Class ScadProfileGeometryHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

In-process SCAD API. Call on the application main thread and dispose returned wrappers.

```csharp
public static class ScadProfileGeometryHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadProfileGeometryHelper](SCADAPI.DotnetHelper.ScadProfileGeometryHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadProfileGeometryHelper_AddArc_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiProfileGeometry__System_Double_System_Double_System_Double_System_Double_System_Double_"></a> AddArc\(ComWrapper<IScadApiProfileGeometry\>, double, double, double, double, double\)

```csharp
public static void AddArc(this ComWrapper<IScadApiProfileGeometry> source, double centerX, double centerY, double radius, double startAngle, double sweepAngle)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfileGeometry](SCADAPI.Model.IScadApiProfileGeometry.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`sweepAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadProfileGeometryHelper_AddLine_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiProfileGeometry__System_Double_System_Double_System_Double_System_Double_"></a> AddLine\(ComWrapper<IScadApiProfileGeometry\>, double, double, double, double\)

```csharp
public static void AddLine(this ComWrapper<IScadApiProfileGeometry> source, double x1, double y1, double x2, double y2)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfileGeometry](SCADAPI.Model.IScadApiProfileGeometry.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadProfileGeometryHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiProfileGeometry__"></a> Clear\(ComWrapper<IScadApiProfileGeometry\>\)

```csharp
public static void Clear(this ComWrapper<IScadApiProfileGeometry> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfileGeometry](SCADAPI.Model.IScadApiProfileGeometry.md)\>

### <a id="SCADAPI_DotnetHelper_ScadProfileGeometryHelper_GetCount_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiProfileGeometry__"></a> GetCount\(ComWrapper<IScadApiProfileGeometry\>\)

```csharp
public static int GetCount(this ComWrapper<IScadApiProfileGeometry> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfileGeometry](SCADAPI.Model.IScadApiProfileGeometry.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadProfileGeometryHelper_GetSegment_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiProfileGeometry__System_Int32_"></a> GetSegment\(ComWrapper<IScadApiProfileGeometry\>, int\)

```csharp
public static TScadApiProfileSegment GetSegment(this ComWrapper<IScadApiProfileGeometry> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfileGeometry](SCADAPI.Model.IScadApiProfileGeometry.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TScadApiProfileSegment](SCADAPI.Model.TScadApiProfileSegment.md)

### <a id="SCADAPI_DotnetHelper_ScadProfileGeometryHelper_TryAddArc_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiProfileGeometry__System_Double_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddArc\(ComWrapper<IScadApiProfileGeometry\>, double, double, double, double, double, out TResultStatus\)

```csharp
public static void TryAddArc(this ComWrapper<IScadApiProfileGeometry> source, double centerX, double centerY, double radius, double startAngle, double sweepAngle, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfileGeometry](SCADAPI.Model.IScadApiProfileGeometry.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`sweepAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadProfileGeometryHelper_TryAddLine_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiProfileGeometry__System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddLine\(ComWrapper<IScadApiProfileGeometry\>, double, double, double, double, out TResultStatus\)

```csharp
public static void TryAddLine(this ComWrapper<IScadApiProfileGeometry> source, double x1, double y1, double x2, double y2, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfileGeometry](SCADAPI.Model.IScadApiProfileGeometry.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadProfileGeometryHelper_TryClear_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiProfileGeometry__CAMAPI_ResultStatus_TResultStatus__"></a> TryClear\(ComWrapper<IScadApiProfileGeometry\>, out TResultStatus\)

```csharp
public static void TryClear(this ComWrapper<IScadApiProfileGeometry> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfileGeometry](SCADAPI.Model.IScadApiProfileGeometry.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadProfileGeometryHelper_TryGetCount_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiProfileGeometry__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetCount\(ComWrapper<IScadApiProfileGeometry\>, out TResultStatus\)

```csharp
public static int TryGetCount(this ComWrapper<IScadApiProfileGeometry> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfileGeometry](SCADAPI.Model.IScadApiProfileGeometry.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadProfileGeometryHelper_TryGetSegment_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiProfileGeometry__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSegment\(ComWrapper<IScadApiProfileGeometry\>, int, out TResultStatus\)

```csharp
public static TScadApiProfileSegment TryGetSegment(this ComWrapper<IScadApiProfileGeometry> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfileGeometry](SCADAPI.Model.IScadApiProfileGeometry.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiProfileSegment](SCADAPI.Model.TScadApiProfileSegment.md)

