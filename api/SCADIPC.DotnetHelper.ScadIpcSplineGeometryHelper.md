# <a id="SCADIPC_DotnetHelper_ScadIpcSplineGeometryHelper"></a> Class ScadIpcSplineGeometryHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcSplineGeometry](SCADIPC.Model.IScadIpcSplineGeometry.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcSplineGeometryHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcSplineGeometryHelper](SCADIPC.DotnetHelper.ScadIpcSplineGeometryHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcSplineGeometryHelper_AddPoint_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSplineGeometry__System_Double_System_Double_"></a> AddPoint\(ComWrapper<IScadIpcSplineGeometry\>, double, double\)

```csharp
public static void AddPoint(this ComWrapper<IScadIpcSplineGeometry> source, double x, double y)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSplineGeometry](SCADIPC.Model.IScadIpcSplineGeometry.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcSplineGeometryHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSplineGeometry__"></a> Clear\(ComWrapper<IScadIpcSplineGeometry\>\)

```csharp
public static void Clear(this ComWrapper<IScadIpcSplineGeometry> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSplineGeometry](SCADIPC.Model.IScadIpcSplineGeometry.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcSplineGeometryHelper_GetCount_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSplineGeometry__"></a> GetCount\(ComWrapper<IScadIpcSplineGeometry\>\)

```csharp
public static int GetCount(this ComWrapper<IScadIpcSplineGeometry> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSplineGeometry](SCADIPC.Model.IScadIpcSplineGeometry.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcSplineGeometryHelper_GetPoint_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSplineGeometry__System_Int32_"></a> GetPoint\(ComWrapper<IScadIpcSplineGeometry\>, int\)

Read a copied control point in plane-local XY, in model units.

```csharp
public static TST2DPoint GetPoint(this ComWrapper<IScadIpcSplineGeometry> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSplineGeometry](SCADIPC.Model.IScadIpcSplineGeometry.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcSplineGeometryHelper_TryAddPoint_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSplineGeometry__System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddPoint\(ComWrapper<IScadIpcSplineGeometry\>, double, double, out TResultStatus\)

```csharp
public static void TryAddPoint(this ComWrapper<IScadIpcSplineGeometry> source, double x, double y, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSplineGeometry](SCADIPC.Model.IScadIpcSplineGeometry.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcSplineGeometryHelper_TryClear_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSplineGeometry__CAMAPI_ResultStatus_TResultStatus__"></a> TryClear\(ComWrapper<IScadIpcSplineGeometry\>, out TResultStatus\)

```csharp
public static void TryClear(this ComWrapper<IScadIpcSplineGeometry> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSplineGeometry](SCADIPC.Model.IScadIpcSplineGeometry.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcSplineGeometryHelper_TryGetCount_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSplineGeometry__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetCount\(ComWrapper<IScadIpcSplineGeometry\>, out TResultStatus\)

```csharp
public static int TryGetCount(this ComWrapper<IScadIpcSplineGeometry> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSplineGeometry](SCADIPC.Model.IScadIpcSplineGeometry.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcSplineGeometryHelper_TryGetPoint_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSplineGeometry__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetPoint\(ComWrapper<IScadIpcSplineGeometry\>, int, out TResultStatus\)

```csharp
public static TST2DPoint TryGetPoint(this ComWrapper<IScadIpcSplineGeometry> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSplineGeometry](SCADIPC.Model.IScadIpcSplineGeometry.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

