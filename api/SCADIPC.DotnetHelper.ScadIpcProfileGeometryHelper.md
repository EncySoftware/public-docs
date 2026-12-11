# <a id="SCADIPC_DotnetHelper_ScadIpcProfileGeometryHelper"></a> Class ScadIpcProfileGeometryHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcProfileGeometry](SCADIPC.Model.IScadIpcProfileGeometry.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcProfileGeometryHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcProfileGeometryHelper](SCADIPC.DotnetHelper.ScadIpcProfileGeometryHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcProfileGeometryHelper_AddArc_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcProfileGeometry__System_Double_System_Double_System_Double_System_Double_System_Double_"></a> AddArc\(ComWrapper<IScadIpcProfileGeometry\>, double, double, double, double, double\)

```csharp
public static void AddArc(this ComWrapper<IScadIpcProfileGeometry> source, double centerX, double centerY, double radius, double startAngle, double sweepAngle)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfileGeometry](SCADIPC.Model.IScadIpcProfileGeometry.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`sweepAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcProfileGeometryHelper_AddLine_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcProfileGeometry__System_Double_System_Double_System_Double_System_Double_"></a> AddLine\(ComWrapper<IScadIpcProfileGeometry\>, double, double, double, double\)

```csharp
public static void AddLine(this ComWrapper<IScadIpcProfileGeometry> source, double x1, double y1, double x2, double y2)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfileGeometry](SCADIPC.Model.IScadIpcProfileGeometry.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcProfileGeometryHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcProfileGeometry__"></a> Clear\(ComWrapper<IScadIpcProfileGeometry\>\)

```csharp
public static void Clear(this ComWrapper<IScadIpcProfileGeometry> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfileGeometry](SCADIPC.Model.IScadIpcProfileGeometry.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcProfileGeometryHelper_GetCount_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcProfileGeometry__"></a> GetCount\(ComWrapper<IScadIpcProfileGeometry\>\)

```csharp
public static int GetCount(this ComWrapper<IScadIpcProfileGeometry> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfileGeometry](SCADIPC.Model.IScadIpcProfileGeometry.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcProfileGeometryHelper_GetSegment_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcProfileGeometry__System_Int32_"></a> GetSegment\(ComWrapper<IScadIpcProfileGeometry\>, int\)

```csharp
public static TScadApiProfileSegment GetSegment(this ComWrapper<IScadIpcProfileGeometry> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfileGeometry](SCADIPC.Model.IScadIpcProfileGeometry.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TScadApiProfileSegment](SCADAPI.Model.TScadApiProfileSegment.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcProfileGeometryHelper_TryAddArc_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcProfileGeometry__System_Double_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddArc\(ComWrapper<IScadIpcProfileGeometry\>, double, double, double, double, double, out TResultStatus\)

```csharp
public static void TryAddArc(this ComWrapper<IScadIpcProfileGeometry> source, double centerX, double centerY, double radius, double startAngle, double sweepAngle, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfileGeometry](SCADIPC.Model.IScadIpcProfileGeometry.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`sweepAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcProfileGeometryHelper_TryAddLine_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcProfileGeometry__System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddLine\(ComWrapper<IScadIpcProfileGeometry\>, double, double, double, double, out TResultStatus\)

```csharp
public static void TryAddLine(this ComWrapper<IScadIpcProfileGeometry> source, double x1, double y1, double x2, double y2, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfileGeometry](SCADIPC.Model.IScadIpcProfileGeometry.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcProfileGeometryHelper_TryClear_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcProfileGeometry__CAMAPI_ResultStatus_TResultStatus__"></a> TryClear\(ComWrapper<IScadIpcProfileGeometry\>, out TResultStatus\)

```csharp
public static void TryClear(this ComWrapper<IScadIpcProfileGeometry> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfileGeometry](SCADIPC.Model.IScadIpcProfileGeometry.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcProfileGeometryHelper_TryGetCount_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcProfileGeometry__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetCount\(ComWrapper<IScadIpcProfileGeometry\>, out TResultStatus\)

```csharp
public static int TryGetCount(this ComWrapper<IScadIpcProfileGeometry> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfileGeometry](SCADIPC.Model.IScadIpcProfileGeometry.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcProfileGeometryHelper_TryGetSegment_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcProfileGeometry__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSegment\(ComWrapper<IScadIpcProfileGeometry\>, int, out TResultStatus\)

```csharp
public static TScadApiProfileSegment TryGetSegment(this ComWrapper<IScadIpcProfileGeometry> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfileGeometry](SCADIPC.Model.IScadIpcProfileGeometry.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiProfileSegment](SCADAPI.Model.TScadApiProfileSegment.md)

