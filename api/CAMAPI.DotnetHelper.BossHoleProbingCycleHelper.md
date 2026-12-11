# <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper"></a> Class BossHoleProbingCycleHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md), [ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)
and [ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md).

```csharp
public static class BossHoleProbingCycleHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[BossHoleProbingCycleHelper](CAMAPI.DotnetHelper.BossHoleProbingCycleHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetCenterPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBossProbingCycle__"></a> GetCenterPoint\(ComWrapper<ICamApiBossProbingCycle\>\)

Center point of the boss in world coordinates.

```csharp
public static TST3DPoint GetCenterPoint(this ComWrapper<ICamApiBossProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetCenterPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingCycle__"></a> GetCenterPoint\(ComWrapper<ICamApiHoleProbingCycle\>\)

Center point of the hole in world coordinates.

```csharp
public static TST3DPoint GetCenterPoint(this ComWrapper<ICamApiHoleProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetCenterPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle__"></a> GetCenterPoint\(ComWrapper<ICamApiHoleProbingProtectedCycle\>\)

Center point of the hole in world coordinates.

```csharp
public static TST3DPoint GetCenterPoint(this ComWrapper<ICamApiHoleProbingProtectedCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetCycleVariantIsAngular_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBossProbingCycle__System_Double__System_Int32__System_Double__"></a> GetCycleVariantIsAngular\(ComWrapper<ICamApiBossProbingCycle\>, out double, out int, out double\)

Returns true if the cycle is in angular variant and fills out-parameters with angular settings.

```csharp
public static bool GetCycleVariantIsAngular(this ComWrapper<ICamApiBossProbingCycle> c, out double startAngle, out int stepCnt, out double angularStep)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`stepCnt` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`angularStep` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetCycleVariantIsAngular_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingCycle__System_Double__System_Int32__System_Double__"></a> GetCycleVariantIsAngular\(ComWrapper<ICamApiHoleProbingCycle\>, out double, out int, out double\)

Returns true if the cycle is in angular variant and fills out-parameters with angular settings.

```csharp
public static bool GetCycleVariantIsAngular(this ComWrapper<ICamApiHoleProbingCycle> c, out double startAngle, out int stepCnt, out double angularStep)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`stepCnt` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`angularStep` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetCycleVariantIsAngular_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle__System_Double__System_Int32__System_Double__"></a> GetCycleVariantIsAngular\(ComWrapper<ICamApiHoleProbingProtectedCycle\>, out double, out int, out double\)

Returns true if the cycle is in angular variant and fills out-parameters with angular settings.

```csharp
public static bool GetCycleVariantIsAngular(this ComWrapper<ICamApiHoleProbingProtectedCycle> c, out double startAngle, out int stepCnt, out double angularStep)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`stepCnt` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`angularStep` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetCycleVariantIsRectangular_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBossProbingCycle__"></a> GetCycleVariantIsRectangular\(ComWrapper<ICamApiBossProbingCycle\>\)

Returns true if the cycle is in rectangular variant.

```csharp
public static bool GetCycleVariantIsRectangular(this ComWrapper<ICamApiBossProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetCycleVariantIsRectangular_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingCycle__"></a> GetCycleVariantIsRectangular\(ComWrapper<ICamApiHoleProbingCycle\>\)

Returns true if the cycle is in rectangular variant.

```csharp
public static bool GetCycleVariantIsRectangular(this ComWrapper<ICamApiHoleProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetCycleVariantIsRectangular_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle__"></a> GetCycleVariantIsRectangular\(ComWrapper<ICamApiHoleProbingProtectedCycle\>\)

Returns true if the cycle is in rectangular variant.

```csharp
public static bool GetCycleVariantIsRectangular(this ComWrapper<ICamApiHoleProbingProtectedCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetDepth_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBossProbingCycle__"></a> GetDepth\(ComWrapper<ICamApiBossProbingCycle\>\)

Probing depth (Z travel during measurement).

```csharp
public static double GetDepth(this ComWrapper<ICamApiBossProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetDepth_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingCycle__"></a> GetDepth\(ComWrapper<ICamApiHoleProbingCycle\>\)

Probing depth (Z travel during measurement).

```csharp
public static double GetDepth(this ComWrapper<ICamApiHoleProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetDepth_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle__"></a> GetDepth\(ComWrapper<ICamApiHoleProbingProtectedCycle\>\)

Probing depth (Z travel during measurement).

```csharp
public static double GetDepth(this ComWrapper<ICamApiHoleProbingProtectedCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBossProbingCycle__"></a> GetDiameter\(ComWrapper<ICamApiBossProbingCycle\>\)

Nominal diameter of the boss.

```csharp
public static double GetDiameter(this ComWrapper<ICamApiBossProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingCycle__"></a> GetDiameter\(ComWrapper<ICamApiHoleProbingCycle\>\)

Nominal diameter of the hole.

```csharp
public static double GetDiameter(this ComWrapper<ICamApiHoleProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle__"></a> GetDiameter\(ComWrapper<ICamApiHoleProbingProtectedCycle\>\)

Nominal diameter of the hole.

```csharp
public static double GetDiameter(this ComWrapper<ICamApiHoleProbingProtectedCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetSideClearance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBossProbingCycle__"></a> GetSideClearance\(ComWrapper<ICamApiBossProbingCycle\>\)

Lateral clearance distance from the boss surface.

```csharp
public static double GetSideClearance(this ComWrapper<ICamApiBossProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetSideClearance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingCycle__"></a> GetSideClearance\(ComWrapper<ICamApiHoleProbingCycle\>\)

Lateral clearance distance from the hole wall.

```csharp
public static double GetSideClearance(this ComWrapper<ICamApiHoleProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetSideClearance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle__"></a> GetSideClearance\(ComWrapper<ICamApiHoleProbingProtectedCycle\>\)

Lateral clearance distance from the hole wall.

```csharp
public static double GetSideClearance(this ComWrapper<ICamApiHoleProbingProtectedCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBossProbingCycle__"></a> GetStock\(ComWrapper<ICamApiBossProbingCycle\>\)

Material allowance (stock) on the boss surface.

```csharp
public static double GetStock(this ComWrapper<ICamApiBossProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingCycle__"></a> GetStock\(ComWrapper<ICamApiHoleProbingCycle\>\)

Material allowance (stock) on the hole surface.

```csharp
public static double GetStock(this ComWrapper<ICamApiHoleProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle__"></a> GetStock\(ComWrapper<ICamApiHoleProbingProtectedCycle\>\)

Material allowance (stock) on the hole surface.

```csharp
public static double GetStock(this ComWrapper<ICamApiHoleProbingProtectedCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetTargetPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBossProbingCycle__"></a> GetTargetPoint\(ComWrapper<ICamApiBossProbingCycle\>\)

First probe touch target point in world coordinates.

```csharp
public static TST3DPoint GetTargetPoint(this ComWrapper<ICamApiBossProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetTargetPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingCycle__"></a> GetTargetPoint\(ComWrapper<ICamApiHoleProbingCycle\>\)

First probe touch target point in world coordinates.

```csharp
public static TST3DPoint GetTargetPoint(this ComWrapper<ICamApiHoleProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetTargetPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle__"></a> GetTargetPoint\(ComWrapper<ICamApiHoleProbingProtectedCycle\>\)

First probe touch target point in world coordinates.

```csharp
public static TST3DPoint GetTargetPoint(this ComWrapper<ICamApiHoleProbingProtectedCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetTargetVector_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBossProbingCycle__"></a> GetTargetVector\(ComWrapper<ICamApiBossProbingCycle\>\)

Probe approach direction vector.

```csharp
public static TST3DPoint GetTargetVector(this ComWrapper<ICamApiBossProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetTargetVector_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingCycle__"></a> GetTargetVector\(ComWrapper<ICamApiHoleProbingCycle\>\)

Probe approach direction vector.

```csharp
public static TST3DPoint GetTargetVector(this ComWrapper<ICamApiHoleProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetTargetVector_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle__"></a> GetTargetVector\(ComWrapper<ICamApiHoleProbingProtectedCycle\>\)

Probe approach direction vector.

```csharp
public static TST3DPoint GetTargetVector(this ComWrapper<ICamApiHoleProbingProtectedCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetTopClearance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBossProbingCycle__"></a> GetTopClearance\(ComWrapper<ICamApiBossProbingCycle\>\)

Clearance distance above the top of the boss.

```csharp
public static double GetTopClearance(this ComWrapper<ICamApiBossProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetTopClearance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingCycle__"></a> GetTopClearance\(ComWrapper<ICamApiHoleProbingCycle\>\)

Clearance distance above the hole entry.

```csharp
public static double GetTopClearance(this ComWrapper<ICamApiHoleProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetTopClearance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle__"></a> GetTopClearance\(ComWrapper<ICamApiHoleProbingProtectedCycle\>\)

Clearance distance above the hole entry.

```csharp
public static double GetTopClearance(this ComWrapper<ICamApiHoleProbingProtectedCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetTopClearanceEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBossProbingCycle__"></a> GetTopClearanceEnabled\(ComWrapper<ICamApiBossProbingCycle\>\)

Whether the top clearance move is enabled.

```csharp
public static bool GetTopClearanceEnabled(this ComWrapper<ICamApiBossProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetTopClearanceEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingCycle__"></a> GetTopClearanceEnabled\(ComWrapper<ICamApiHoleProbingCycle\>\)

Whether the top clearance move is enabled.

```csharp
public static bool GetTopClearanceEnabled(this ComWrapper<ICamApiHoleProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_GetTopClearanceEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle__"></a> GetTopClearanceEnabled\(ComWrapper<ICamApiHoleProbingProtectedCycle\>\)

Whether the top clearance move is enabled.

```csharp
public static bool GetTopClearanceEnabled(this ComWrapper<ICamApiHoleProbingProtectedCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetCenterPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBossProbingCycle__STTypes_TST3DPoint_"></a> SetCenterPoint\(ComWrapper<ICamApiBossProbingCycle\>, TST3DPoint\)

```csharp
public static void SetCenterPoint(this ComWrapper<ICamApiBossProbingCycle> c, TST3DPoint v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

`v` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetCenterPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingCycle__STTypes_TST3DPoint_"></a> SetCenterPoint\(ComWrapper<ICamApiHoleProbingCycle\>, TST3DPoint\)

```csharp
public static void SetCenterPoint(this ComWrapper<ICamApiHoleProbingCycle> c, TST3DPoint v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

`v` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetCenterPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle__STTypes_TST3DPoint_"></a> SetCenterPoint\(ComWrapper<ICamApiHoleProbingProtectedCycle\>, TST3DPoint\)

```csharp
public static void SetCenterPoint(this ComWrapper<ICamApiHoleProbingProtectedCycle> c, TST3DPoint v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

`v` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetCycleVariantIsAngular_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBossProbingCycle__System_Double_System_Int32_System_Double_"></a> SetCycleVariantIsAngular\(ComWrapper<ICamApiBossProbingCycle\>, double, int, double\)

Switch the cycle to angular (multi-touch) variant.

```csharp
public static void SetCycleVariantIsAngular(this ComWrapper<ICamApiBossProbingCycle> c, double startAngle, int stepCnt, double angularStep)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`stepCnt` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`angularStep` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetCycleVariantIsAngular_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingCycle__System_Double_System_Int32_System_Double_"></a> SetCycleVariantIsAngular\(ComWrapper<ICamApiHoleProbingCycle\>, double, int, double\)

Switch the cycle to angular (multi-touch) variant.

```csharp
public static void SetCycleVariantIsAngular(this ComWrapper<ICamApiHoleProbingCycle> c, double startAngle, int stepCnt, double angularStep)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`stepCnt` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`angularStep` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetCycleVariantIsAngular_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle__System_Double_System_Int32_System_Double_"></a> SetCycleVariantIsAngular\(ComWrapper<ICamApiHoleProbingProtectedCycle\>, double, int, double\)

Switch the cycle to angular (multi-touch) variant.

```csharp
public static void SetCycleVariantIsAngular(this ComWrapper<ICamApiHoleProbingProtectedCycle> c, double startAngle, int stepCnt, double angularStep)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`stepCnt` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`angularStep` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetCycleVariantIsRectangular_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBossProbingCycle__"></a> SetCycleVariantIsRectangular\(ComWrapper<ICamApiBossProbingCycle\>\)

Switch the cycle to rectangular (4-touch) variant.

```csharp
public static void SetCycleVariantIsRectangular(this ComWrapper<ICamApiBossProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetCycleVariantIsRectangular_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingCycle__"></a> SetCycleVariantIsRectangular\(ComWrapper<ICamApiHoleProbingCycle\>\)

Switch the cycle to rectangular (4-touch) variant.

```csharp
public static void SetCycleVariantIsRectangular(this ComWrapper<ICamApiHoleProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetCycleVariantIsRectangular_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle__"></a> SetCycleVariantIsRectangular\(ComWrapper<ICamApiHoleProbingProtectedCycle\>\)

Switch the cycle to rectangular (4-touch) variant.

```csharp
public static void SetCycleVariantIsRectangular(this ComWrapper<ICamApiHoleProbingProtectedCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetDepth_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBossProbingCycle__System_Double_"></a> SetDepth\(ComWrapper<ICamApiBossProbingCycle\>, double\)

```csharp
public static void SetDepth(this ComWrapper<ICamApiBossProbingCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetDepth_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingCycle__System_Double_"></a> SetDepth\(ComWrapper<ICamApiHoleProbingCycle\>, double\)

```csharp
public static void SetDepth(this ComWrapper<ICamApiHoleProbingCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetDepth_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle__System_Double_"></a> SetDepth\(ComWrapper<ICamApiHoleProbingProtectedCycle\>, double\)

```csharp
public static void SetDepth(this ComWrapper<ICamApiHoleProbingProtectedCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBossProbingCycle__System_Double_"></a> SetDiameter\(ComWrapper<ICamApiBossProbingCycle\>, double\)

```csharp
public static void SetDiameter(this ComWrapper<ICamApiBossProbingCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingCycle__System_Double_"></a> SetDiameter\(ComWrapper<ICamApiHoleProbingCycle\>, double\)

```csharp
public static void SetDiameter(this ComWrapper<ICamApiHoleProbingCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle__System_Double_"></a> SetDiameter\(ComWrapper<ICamApiHoleProbingProtectedCycle\>, double\)

```csharp
public static void SetDiameter(this ComWrapper<ICamApiHoleProbingProtectedCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetFirstSideGeometryItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBossProbingCycle__System_String_"></a> SetFirstSideGeometryItem\(ComWrapper<ICamApiBossProbingCycle\>, string\)

Sets the geometry item (model face) for the probing side.

```csharp
public static void SetFirstSideGeometryItem(this ComWrapper<ICamApiBossProbingCycle> c, string fullName)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

`fullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetFirstSideGeometryItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingCycle__System_String_"></a> SetFirstSideGeometryItem\(ComWrapper<ICamApiHoleProbingCycle\>, string\)

Sets the geometry item (model face) for the probing side.

```csharp
public static void SetFirstSideGeometryItem(this ComWrapper<ICamApiHoleProbingCycle> c, string fullName)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

`fullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetFirstSideGeometryItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle__System_String_"></a> SetFirstSideGeometryItem\(ComWrapper<ICamApiHoleProbingProtectedCycle\>, string\)

Sets the geometry item (model face) for the probing side.

```csharp
public static void SetFirstSideGeometryItem(this ComWrapper<ICamApiHoleProbingProtectedCycle> c, string fullName)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

`fullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetSideClearance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBossProbingCycle__System_Double_"></a> SetSideClearance\(ComWrapper<ICamApiBossProbingCycle\>, double\)

```csharp
public static void SetSideClearance(this ComWrapper<ICamApiBossProbingCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetSideClearance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingCycle__System_Double_"></a> SetSideClearance\(ComWrapper<ICamApiHoleProbingCycle\>, double\)

```csharp
public static void SetSideClearance(this ComWrapper<ICamApiHoleProbingCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetSideClearance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle__System_Double_"></a> SetSideClearance\(ComWrapper<ICamApiHoleProbingProtectedCycle\>, double\)

```csharp
public static void SetSideClearance(this ComWrapper<ICamApiHoleProbingProtectedCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBossProbingCycle__System_Double_"></a> SetStock\(ComWrapper<ICamApiBossProbingCycle\>, double\)

```csharp
public static void SetStock(this ComWrapper<ICamApiBossProbingCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingCycle__System_Double_"></a> SetStock\(ComWrapper<ICamApiHoleProbingCycle\>, double\)

```csharp
public static void SetStock(this ComWrapper<ICamApiHoleProbingCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle__System_Double_"></a> SetStock\(ComWrapper<ICamApiHoleProbingProtectedCycle\>, double\)

```csharp
public static void SetStock(this ComWrapper<ICamApiHoleProbingProtectedCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetTargetPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBossProbingCycle__STTypes_TST3DPoint_"></a> SetTargetPoint\(ComWrapper<ICamApiBossProbingCycle\>, TST3DPoint\)

```csharp
public static void SetTargetPoint(this ComWrapper<ICamApiBossProbingCycle> c, TST3DPoint v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

`v` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetTargetPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingCycle__STTypes_TST3DPoint_"></a> SetTargetPoint\(ComWrapper<ICamApiHoleProbingCycle\>, TST3DPoint\)

```csharp
public static void SetTargetPoint(this ComWrapper<ICamApiHoleProbingCycle> c, TST3DPoint v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

`v` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetTargetPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle__STTypes_TST3DPoint_"></a> SetTargetPoint\(ComWrapper<ICamApiHoleProbingProtectedCycle\>, TST3DPoint\)

```csharp
public static void SetTargetPoint(this ComWrapper<ICamApiHoleProbingProtectedCycle> c, TST3DPoint v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

`v` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetTargetVector_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBossProbingCycle__STTypes_TST3DPoint_"></a> SetTargetVector\(ComWrapper<ICamApiBossProbingCycle\>, TST3DPoint\)

```csharp
public static void SetTargetVector(this ComWrapper<ICamApiBossProbingCycle> c, TST3DPoint v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

`v` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetTargetVector_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingCycle__STTypes_TST3DPoint_"></a> SetTargetVector\(ComWrapper<ICamApiHoleProbingCycle\>, TST3DPoint\)

```csharp
public static void SetTargetVector(this ComWrapper<ICamApiHoleProbingCycle> c, TST3DPoint v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

`v` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetTargetVector_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle__STTypes_TST3DPoint_"></a> SetTargetVector\(ComWrapper<ICamApiHoleProbingProtectedCycle\>, TST3DPoint\)

```csharp
public static void SetTargetVector(this ComWrapper<ICamApiHoleProbingProtectedCycle> c, TST3DPoint v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

`v` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetTopClearance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBossProbingCycle__System_Double_"></a> SetTopClearance\(ComWrapper<ICamApiBossProbingCycle\>, double\)

```csharp
public static void SetTopClearance(this ComWrapper<ICamApiBossProbingCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetTopClearance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingCycle__System_Double_"></a> SetTopClearance\(ComWrapper<ICamApiHoleProbingCycle\>, double\)

```csharp
public static void SetTopClearance(this ComWrapper<ICamApiHoleProbingCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetTopClearance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle__System_Double_"></a> SetTopClearance\(ComWrapper<ICamApiHoleProbingProtectedCycle\>, double\)

```csharp
public static void SetTopClearance(this ComWrapper<ICamApiHoleProbingProtectedCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetTopClearanceEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBossProbingCycle__System_Boolean_"></a> SetTopClearanceEnabled\(ComWrapper<ICamApiBossProbingCycle\>, bool\)

```csharp
public static void SetTopClearanceEnabled(this ComWrapper<ICamApiBossProbingCycle> c, bool v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

`v` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetTopClearanceEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingCycle__System_Boolean_"></a> SetTopClearanceEnabled\(ComWrapper<ICamApiHoleProbingCycle\>, bool\)

```csharp
public static void SetTopClearanceEnabled(this ComWrapper<ICamApiHoleProbingCycle> c, bool v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

`v` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_BossHoleProbingCycleHelper_SetTopClearanceEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle__System_Boolean_"></a> SetTopClearanceEnabled\(ComWrapper<ICamApiHoleProbingProtectedCycle\>, bool\)

```csharp
public static void SetTopClearanceEnabled(this ComWrapper<ICamApiHoleProbingProtectedCycle> c, bool v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

`v` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

