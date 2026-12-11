# <a id="CAMIPC_DotnetHelper_Curve2DModelItemHelper"></a> Class Curve2DModelItemHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcCurve2DModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurve2DModelItem.md)

```csharp
public static class Curve2DModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Curve2DModelItemHelper](CAMIPC.DotnetHelper.Curve2DModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_Curve2DModelItemHelper_EndLimit_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem__"></a> EndLimit\(ComWrapper<ICamIpcCurve2DModelItem\>\)

Machining limit at the end of the curve geometry, in global coordinates

```csharp
public static TST3DPoint EndLimit(this ComWrapper<ICamIpcCurve2DModelItem> curve2DModelItemCom)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurve2DModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurve2DModelItem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_Curve2DModelItemHelper_GetTrimmedCurve_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem__"></a> GetTrimmedCurve\(ComWrapper<ICamIpcCurve2DModelItem\>\)

The curve after applying the limits, the one the toolpath follows, in global coordinates

```csharp
public static ComWrapper<ICamIpcCurve> GetTrimmedCurve(this ComWrapper<ICamIpcCurve2DModelItem> curve2DModelItemCom)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurve2DModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurve2DModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurve](CAMIPC.CurveTypes.ICamIpcCurve.md)\>

### <a id="CAMIPC_DotnetHelper_Curve2DModelItemHelper_GetUntrimmedCurve_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem__"></a> GetUntrimmedCurve\(ComWrapper<ICamIpcCurve2DModelItem\>\)

The curve the limits are applied to: not trimmed, in global coordinates. See ICamApiCurve2DModelItem.GetUntrimmedCurve

```csharp
public static ComWrapper<ICamIpcCurve> GetUntrimmedCurve(this ComWrapper<ICamIpcCurve2DModelItem> curve2DModelItemCom)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurve2DModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurve2DModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurve](CAMIPC.CurveTypes.ICamIpcCurve.md)\>

### <a id="CAMIPC_DotnetHelper_Curve2DModelItemHelper_IsStartPointFixed_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem__"></a> IsStartPointFixed\(ComWrapper<ICamIpcCurve2DModelItem\>\)

The start point of the machining is fixed, otherwise the calculation of the operation chooses it

```csharp
public static bool IsStartPointFixed(this ComWrapper<ICamIpcCurve2DModelItem> curve2DModelItemCom)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurve2DModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurve2DModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_Curve2DModelItemHelper_ResetStartPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem__"></a> ResetStartPoint\(ComWrapper<ICamIpcCurve2DModelItem\>\)

Releases the start point of the machining on a closed curve to the calculation. Throws on failure.

```csharp
public static void ResetStartPoint(this ComWrapper<ICamIpcCurve2DModelItem> curve2DModelItemCom)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurve2DModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurve2DModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_Curve2DModelItemHelper_SetEndLimit_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem__STTypes_TST3DPoint_"></a> SetEndLimit\(ComWrapper<ICamIpcCurve2DModelItem\>, TST3DPoint\)

Sets the end limit as dragging the end marker does. Throws on failure.

```csharp
public static void SetEndLimit(this ComWrapper<ICamIpcCurve2DModelItem> curve2DModelItemCom, TST3DPoint point)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurve2DModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurve2DModelItem.md)\>

`point` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_Curve2DModelItemHelper_SetStartLimit_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem__STTypes_TST3DPoint_"></a> SetStartLimit\(ComWrapper<ICamIpcCurve2DModelItem\>, TST3DPoint\)

Sets the start limit as dragging the start marker does. Throws on failure.

```csharp
public static void SetStartLimit(this ComWrapper<ICamIpcCurve2DModelItem> curve2DModelItemCom, TST3DPoint point)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurve2DModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurve2DModelItem.md)\>

`point` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_Curve2DModelItemHelper_SetStartPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem__STTypes_TST3DPoint_"></a> SetStartPoint\(ComWrapper<ICamIpcCurve2DModelItem\>, TST3DPoint\)

Fixes the start point of the machining on a closed curve. Throws on failure.

```csharp
public static void SetStartPoint(this ComWrapper<ICamIpcCurve2DModelItem> curve2DModelItemCom, TST3DPoint point)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurve2DModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurve2DModelItem.md)\>

`point` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_Curve2DModelItemHelper_StartLimit_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem__"></a> StartLimit\(ComWrapper<ICamIpcCurve2DModelItem\>\)

Machining limit at the start of the curve geometry, in global coordinates

```csharp
public static TST3DPoint StartLimit(this ComWrapper<ICamIpcCurve2DModelItem> curve2DModelItemCom)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurve2DModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurve2DModelItem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_Curve2DModelItemHelper_StartPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem__"></a> StartPoint\(ComWrapper<ICamIpcCurve2DModelItem\>\)

Start point of the machining on a closed curve, in global coordinates. See ICamApiCurve2DModelItem.StartPoint

```csharp
public static TST3DPoint StartPoint(this ComWrapper<ICamIpcCurve2DModelItem> curve2DModelItemCom)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurve2DModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurve2DModelItem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_Curve2DModelItemHelper_TryResetStartPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem__CAMAPI_ResultStatus_TResultStatus__"></a> TryResetStartPoint\(ComWrapper<ICamIpcCurve2DModelItem\>, out TResultStatus\)

Releases the start point of the machining on a closed curve to the calculation. Returns the failure in <code class="paramref">status</code>.

```csharp
public static void TryResetStartPoint(this ComWrapper<ICamIpcCurve2DModelItem> curve2DModelItemCom, out TResultStatus status)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurve2DModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurve2DModelItem.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_DotnetHelper_Curve2DModelItemHelper_TrySetEndLimit_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem__STTypes_TST3DPoint_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetEndLimit\(ComWrapper<ICamIpcCurve2DModelItem\>, TST3DPoint, out TResultStatus\)

Sets the end limit as dragging the end marker does. Returns the failure in <code class="paramref">status</code>.

```csharp
public static void TrySetEndLimit(this ComWrapper<ICamIpcCurve2DModelItem> curve2DModelItemCom, TST3DPoint point, out TResultStatus status)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurve2DModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurve2DModelItem.md)\>

`point` [TST3DPoint](STTypes.TST3DPoint.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_DotnetHelper_Curve2DModelItemHelper_TrySetStartLimit_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem__STTypes_TST3DPoint_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetStartLimit\(ComWrapper<ICamIpcCurve2DModelItem\>, TST3DPoint, out TResultStatus\)

Sets the start limit as dragging the start marker does. Returns the failure in <code class="paramref">status</code>.

```csharp
public static void TrySetStartLimit(this ComWrapper<ICamIpcCurve2DModelItem> curve2DModelItemCom, TST3DPoint point, out TResultStatus status)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurve2DModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurve2DModelItem.md)\>

`point` [TST3DPoint](STTypes.TST3DPoint.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_DotnetHelper_Curve2DModelItemHelper_TrySetStartPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem__STTypes_TST3DPoint_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetStartPoint\(ComWrapper<ICamIpcCurve2DModelItem\>, TST3DPoint, out TResultStatus\)

Fixes the start point of the machining on a closed curve. Returns the failure in <code class="paramref">status</code>.

```csharp
public static void TrySetStartPoint(this ComWrapper<ICamIpcCurve2DModelItem> curve2DModelItemCom, TST3DPoint point, out TResultStatus status)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurve2DModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurve2DModelItem.md)\>

`point` [TST3DPoint](STTypes.TST3DPoint.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

