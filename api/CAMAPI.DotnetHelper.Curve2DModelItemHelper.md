# <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper"></a> Class Curve2DModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)

```csharp
public static class Curve2DModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Curve2DModelItemHelper](CAMAPI.DotnetHelper.Curve2DModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_Compensated_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__"></a> Compensated\(ComWrapper<ICamApiCurve2DModelItem\>\)

Tool radius compensation is applied to this curve

```csharp
public static bool Compensated(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_Compensation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__"></a> Compensation\(ComWrapper<ICamApiCurve2DModelItem\>\)

Legacy alias of [Compensated(ComWrapper\<ICamApiCurve2DModelItem\>)](CAMAPI.DotnetHelper.Curve2DModelItemHelper.md#CAMAPI_DotnetHelper_Curve2DModelItemHelper_Compensated_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__). Reads the same Pascal field
(<code>fCompensated</code>) but the getter goes through <code>Compens</code>, which
can return a different value after SaveCurrentProject due to XMLProp
event ordering. Use [Compensated(ComWrapper\<ICamApiCurve2DModelItem\>)](CAMAPI.DotnetHelper.Curve2DModelItemHelper.md#CAMAPI_DotnetHelper_Curve2DModelItemHelper_Compensated_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__) as the canonical contract.

```csharp
[Obsolete("Use Compensated — it reads the same backing field directly. Compensation getter may return stale value after Save due to XMLProp event ordering. Kept for ABI compat.")]
public static bool Compensation(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_EndLimit_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__"></a> EndLimit\(ComWrapper<ICamApiCurve2DModelItem\>\)

Machining limit at the end of the curve geometry, in global coordinates

```csharp
public static TST3DPoint EndLimit(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_GetTrimmedCurve_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__"></a> GetTrimmedCurve\(ComWrapper<ICamApiCurve2DModelItem\>\)

The curve after applying the limits, the one the toolpath follows, in global coordinates

```csharp
public static ComWrapper<ICamApiCurve> GetTrimmedCurve(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)\>

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_GetUntrimmedCurve_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__"></a> GetUntrimmedCurve\(ComWrapper<ICamApiCurve2DModelItem\>\)

The curve the limits are applied to: not trimmed, in global coordinates. See [GetUntrimmedCurve(out TResultStatus)](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md#CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem_GetUntrimmedCurve_CAMAPI_ResultStatus_TResultStatus__)

```csharp
public static ComWrapper<ICamApiCurve> GetUntrimmedCurve(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)\>

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_IsInverted_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__"></a> IsInverted\(ComWrapper<ICamApiCurve2DModelItem\>\)

Curve direction is inverted

```csharp
public static bool IsInverted(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_IsLeft_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__"></a> IsLeft\(ComWrapper<ICamApiCurve2DModelItem\>\)

Machining side of 2D curve

```csharp
public static bool IsLeft(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_IsStartPointFixed_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__"></a> IsStartPointFixed\(ComWrapper<ICamApiCurve2DModelItem\>\)

The start point of the machining is fixed, otherwise the calculation of the operation chooses it

```csharp
public static bool IsStartPointFixed(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_ResetStartPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__"></a> ResetStartPoint\(ComWrapper<ICamApiCurve2DModelItem\>\)

Releases the start point of the machining on a closed curve to the calculation. Throws on failure.

```csharp
public static void ResetStartPoint(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_SetCompensated_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__System_Boolean_"></a> SetCompensated\(ComWrapper<ICamApiCurve2DModelItem\>, bool\)

Tool radius compensation is applied to this curve

```csharp
public static void SetCompensated(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom, bool value)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_SetCompensation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__System_Boolean_"></a> SetCompensation\(ComWrapper<ICamApiCurve2DModelItem\>, bool\)

Legacy alias of [SetCompensated(ComWrapper\<ICamApiCurve2DModelItem\>, bool)](CAMAPI.DotnetHelper.Curve2DModelItemHelper.md#CAMAPI_DotnetHelper_Curve2DModelItemHelper_SetCompensated_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__System_Boolean_). Internally delegates to the
same Pascal field via <code>SetCompens → Compensated := value</code>. Use
[SetCompensated(ComWrapper\<ICamApiCurve2DModelItem\>, bool)](CAMAPI.DotnetHelper.Curve2DModelItemHelper.md#CAMAPI_DotnetHelper_Curve2DModelItemHelper_SetCompensated_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__System_Boolean_) directly to avoid the alias confusion.

```csharp
[Obsolete("Use SetCompensated — same backing field, but Compensation setter goes through SetCompens which adds an extra layer. Kept for ABI compat.")]
public static void SetCompensation(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom, bool value)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_SetEndLimit_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__STTypes_TST3DPoint_"></a> SetEndLimit\(ComWrapper<ICamApiCurve2DModelItem\>, TST3DPoint\)

Sets the end limit as dragging the end marker does. Throws on failure.

```csharp
public static void SetEndLimit(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom, TST3DPoint point)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

`point` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_SetIsInverted_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__System_Boolean_"></a> SetIsInverted\(ComWrapper<ICamApiCurve2DModelItem\>, bool\)

Curve direction is inverted

```csharp
public static void SetIsInverted(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom, bool value)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_SetIsLeft_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__System_Boolean_"></a> SetIsLeft\(ComWrapper<ICamApiCurve2DModelItem\>, bool\)

Machining side of 2D curve

```csharp
public static void SetIsLeft(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom, bool value)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_SetStartLimit_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__STTypes_TST3DPoint_"></a> SetStartLimit\(ComWrapper<ICamApiCurve2DModelItem\>, TST3DPoint\)

Sets the start limit as dragging the start marker does. Throws on failure.

```csharp
public static void SetStartLimit(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom, TST3DPoint point)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

`point` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_SetStartPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__STTypes_TST3DPoint_"></a> SetStartPoint\(ComWrapper<ICamApiCurve2DModelItem\>, TST3DPoint\)

Fixes the start point of the machining on a closed curve. Throws on failure.

```csharp
public static void SetStartPoint(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom, TST3DPoint point)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

`point` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__System_Double_"></a> SetStock\(ComWrapper<ICamApiCurve2DModelItem\>, double\)

```csharp
public static void SetStock(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom, double value)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_SetWithReturn_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__System_Boolean_"></a> SetWithReturn\(ComWrapper<ICamApiCurve2DModelItem\>, bool\)

Use lead-in and lead-out moves for 2D curve

```csharp
public static void SetWithReturn(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom, bool value)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_StartLimit_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__"></a> StartLimit\(ComWrapper<ICamApiCurve2DModelItem\>\)

Machining limit at the start of the curve geometry, in global coordinates

```csharp
public static TST3DPoint StartLimit(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_StartPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__"></a> StartPoint\(ComWrapper<ICamApiCurve2DModelItem\>\)

Start point of the machining on a closed curve, in global coordinates. See [StartPoint](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md#CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem_StartPoint)

```csharp
public static TST3DPoint StartPoint(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_Stock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__"></a> Stock\(ComWrapper<ICamApiCurve2DModelItem\>\)

```csharp
public static double Stock(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_TryResetStartPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__CAMAPI_ResultStatus_TResultStatus__"></a> TryResetStartPoint\(ComWrapper<ICamApiCurve2DModelItem\>, out TResultStatus\)

Releases the start point of the machining on a closed curve to the calculation. Returns the failure in <code class="paramref">status</code>.

```csharp
public static void TryResetStartPoint(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom, out TResultStatus status)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_TrySetEndLimit_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__STTypes_TST3DPoint_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetEndLimit\(ComWrapper<ICamApiCurve2DModelItem\>, TST3DPoint, out TResultStatus\)

Sets the end limit as dragging the end marker does. Returns the failure in <code class="paramref">status</code>.

```csharp
public static void TrySetEndLimit(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom, TST3DPoint point, out TResultStatus status)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

`point` [TST3DPoint](STTypes.TST3DPoint.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_TrySetStartLimit_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__STTypes_TST3DPoint_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetStartLimit\(ComWrapper<ICamApiCurve2DModelItem\>, TST3DPoint, out TResultStatus\)

Sets the start limit as dragging the start marker does. Returns the failure in <code class="paramref">status</code>.

```csharp
public static void TrySetStartLimit(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom, TST3DPoint point, out TResultStatus status)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

`point` [TST3DPoint](STTypes.TST3DPoint.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_TrySetStartPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__STTypes_TST3DPoint_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetStartPoint\(ComWrapper<ICamApiCurve2DModelItem\>, TST3DPoint, out TResultStatus\)

Fixes the start point of the machining on a closed curve. Returns the failure in <code class="paramref">status</code>.

```csharp
public static void TrySetStartPoint(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom, TST3DPoint point, out TResultStatus status)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

`point` [TST3DPoint](STTypes.TST3DPoint.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemHelper_WithReturn_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem__"></a> WithReturn\(ComWrapper<ICamApiCurve2DModelItem\>\)

Use lead-in and lead-out moves for 2D curve

```csharp
public static bool WithReturn(this ComWrapper<ICamApiCurve2DModelItem> curve2DModelItemCom)
```

#### Parameters

`curve2DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

