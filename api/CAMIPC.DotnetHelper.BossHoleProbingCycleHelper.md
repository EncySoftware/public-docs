# <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper"></a> Class BossHoleProbingCycleHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md), [ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)
and [ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md).

```csharp
public static class BossHoleProbingCycleHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[BossHoleProbingCycleHelper](CAMIPC.DotnetHelper.BossHoleProbingCycleHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetCenterPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle__"></a> GetCenterPoint\(ComWrapper<ICamIpcBossProbingCycle\>\)

Center point of the boss in world coordinates.

```csharp
public static TST3DPoint GetCenterPoint(this ComWrapper<ICamIpcBossProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetCenterPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingCycle__"></a> GetCenterPoint\(ComWrapper<ICamIpcHoleProbingCycle\>\)

Center point of the hole in world coordinates.

```csharp
public static TST3DPoint GetCenterPoint(this ComWrapper<ICamIpcHoleProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetCenterPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle__"></a> GetCenterPoint\(ComWrapper<ICamIpcHoleProbingProtectedCycle\>\)

Center point of the hole in world coordinates.

```csharp
public static TST3DPoint GetCenterPoint(this ComWrapper<ICamIpcHoleProbingProtectedCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetCycleVariantIsAngular_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle__System_Double__System_Int32__System_Double__"></a> GetCycleVariantIsAngular\(ComWrapper<ICamIpcBossProbingCycle\>, out double, out int, out double\)

Returns true if the cycle is in angular variant and fills out-parameters with angular settings.

```csharp
public static bool GetCycleVariantIsAngular(this ComWrapper<ICamIpcBossProbingCycle> c, out double startAngle, out int stepCnt, out double angularStep)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)\>

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`stepCnt` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`angularStep` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetCycleVariantIsAngular_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingCycle__System_Double__System_Int32__System_Double__"></a> GetCycleVariantIsAngular\(ComWrapper<ICamIpcHoleProbingCycle\>, out double, out int, out double\)

Returns true if the cycle is in angular variant and fills out-parameters with angular settings.

```csharp
public static bool GetCycleVariantIsAngular(this ComWrapper<ICamIpcHoleProbingCycle> c, out double startAngle, out int stepCnt, out double angularStep)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)\>

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`stepCnt` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`angularStep` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetCycleVariantIsAngular_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle__System_Double__System_Int32__System_Double__"></a> GetCycleVariantIsAngular\(ComWrapper<ICamIpcHoleProbingProtectedCycle\>, out double, out int, out double\)

Returns true if the cycle is in angular variant and fills out-parameters with angular settings.

```csharp
public static bool GetCycleVariantIsAngular(this ComWrapper<ICamIpcHoleProbingProtectedCycle> c, out double startAngle, out int stepCnt, out double angularStep)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)\>

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`stepCnt` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`angularStep` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetCycleVariantIsRectangular_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle__"></a> GetCycleVariantIsRectangular\(ComWrapper<ICamIpcBossProbingCycle\>\)

Returns true if the cycle is in rectangular variant.

```csharp
public static bool GetCycleVariantIsRectangular(this ComWrapper<ICamIpcBossProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetCycleVariantIsRectangular_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingCycle__"></a> GetCycleVariantIsRectangular\(ComWrapper<ICamIpcHoleProbingCycle\>\)

Returns true if the cycle is in rectangular variant.

```csharp
public static bool GetCycleVariantIsRectangular(this ComWrapper<ICamIpcHoleProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetCycleVariantIsRectangular_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle__"></a> GetCycleVariantIsRectangular\(ComWrapper<ICamIpcHoleProbingProtectedCycle\>\)

Returns true if the cycle is in rectangular variant.

```csharp
public static bool GetCycleVariantIsRectangular(this ComWrapper<ICamIpcHoleProbingProtectedCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetDepth_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle__"></a> GetDepth\(ComWrapper<ICamIpcBossProbingCycle\>\)

Probing depth (Z travel during measurement).

```csharp
public static double GetDepth(this ComWrapper<ICamIpcBossProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetDepth_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingCycle__"></a> GetDepth\(ComWrapper<ICamIpcHoleProbingCycle\>\)

Probing depth (Z travel during measurement).

```csharp
public static double GetDepth(this ComWrapper<ICamIpcHoleProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetDepth_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle__"></a> GetDepth\(ComWrapper<ICamIpcHoleProbingProtectedCycle\>\)

Probing depth (Z travel during measurement).

```csharp
public static double GetDepth(this ComWrapper<ICamIpcHoleProbingProtectedCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle__"></a> GetDiameter\(ComWrapper<ICamIpcBossProbingCycle\>\)

Nominal diameter of the boss.

```csharp
public static double GetDiameter(this ComWrapper<ICamIpcBossProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingCycle__"></a> GetDiameter\(ComWrapper<ICamIpcHoleProbingCycle\>\)

Nominal diameter of the hole.

```csharp
public static double GetDiameter(this ComWrapper<ICamIpcHoleProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle__"></a> GetDiameter\(ComWrapper<ICamIpcHoleProbingProtectedCycle\>\)

Nominal diameter of the hole.

```csharp
public static double GetDiameter(this ComWrapper<ICamIpcHoleProbingProtectedCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetSideClearance_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle__"></a> GetSideClearance\(ComWrapper<ICamIpcBossProbingCycle\>\)

Lateral clearance distance from the boss surface.

```csharp
public static double GetSideClearance(this ComWrapper<ICamIpcBossProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetSideClearance_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingCycle__"></a> GetSideClearance\(ComWrapper<ICamIpcHoleProbingCycle\>\)

Lateral clearance distance from the hole wall.

```csharp
public static double GetSideClearance(this ComWrapper<ICamIpcHoleProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetSideClearance_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle__"></a> GetSideClearance\(ComWrapper<ICamIpcHoleProbingProtectedCycle\>\)

Lateral clearance distance from the hole wall.

```csharp
public static double GetSideClearance(this ComWrapper<ICamIpcHoleProbingProtectedCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle__"></a> GetStock\(ComWrapper<ICamIpcBossProbingCycle\>\)

Material allowance (stock) on the boss surface.

```csharp
public static double GetStock(this ComWrapper<ICamIpcBossProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingCycle__"></a> GetStock\(ComWrapper<ICamIpcHoleProbingCycle\>\)

Material allowance (stock) on the hole surface.

```csharp
public static double GetStock(this ComWrapper<ICamIpcHoleProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle__"></a> GetStock\(ComWrapper<ICamIpcHoleProbingProtectedCycle\>\)

Material allowance (stock) on the hole surface.

```csharp
public static double GetStock(this ComWrapper<ICamIpcHoleProbingProtectedCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetTargetPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle__"></a> GetTargetPoint\(ComWrapper<ICamIpcBossProbingCycle\>\)

First probe touch target point in world coordinates.

```csharp
public static TST3DPoint GetTargetPoint(this ComWrapper<ICamIpcBossProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetTargetPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingCycle__"></a> GetTargetPoint\(ComWrapper<ICamIpcHoleProbingCycle\>\)

First probe touch target point in world coordinates.

```csharp
public static TST3DPoint GetTargetPoint(this ComWrapper<ICamIpcHoleProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetTargetPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle__"></a> GetTargetPoint\(ComWrapper<ICamIpcHoleProbingProtectedCycle\>\)

First probe touch target point in world coordinates.

```csharp
public static TST3DPoint GetTargetPoint(this ComWrapper<ICamIpcHoleProbingProtectedCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetTargetVector_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle__"></a> GetTargetVector\(ComWrapper<ICamIpcBossProbingCycle\>\)

Probe approach direction vector.

```csharp
public static TST3DPoint GetTargetVector(this ComWrapper<ICamIpcBossProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetTargetVector_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingCycle__"></a> GetTargetVector\(ComWrapper<ICamIpcHoleProbingCycle\>\)

Probe approach direction vector.

```csharp
public static TST3DPoint GetTargetVector(this ComWrapper<ICamIpcHoleProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetTargetVector_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle__"></a> GetTargetVector\(ComWrapper<ICamIpcHoleProbingProtectedCycle\>\)

Probe approach direction vector.

```csharp
public static TST3DPoint GetTargetVector(this ComWrapper<ICamIpcHoleProbingProtectedCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetTopClearance_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle__"></a> GetTopClearance\(ComWrapper<ICamIpcBossProbingCycle\>\)

Clearance distance above the top of the boss.

```csharp
public static double GetTopClearance(this ComWrapper<ICamIpcBossProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetTopClearance_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingCycle__"></a> GetTopClearance\(ComWrapper<ICamIpcHoleProbingCycle\>\)

Clearance distance above the hole entry.

```csharp
public static double GetTopClearance(this ComWrapper<ICamIpcHoleProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetTopClearance_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle__"></a> GetTopClearance\(ComWrapper<ICamIpcHoleProbingProtectedCycle\>\)

Clearance distance above the hole entry.

```csharp
public static double GetTopClearance(this ComWrapper<ICamIpcHoleProbingProtectedCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetTopClearanceEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle__"></a> GetTopClearanceEnabled\(ComWrapper<ICamIpcBossProbingCycle\>\)

Whether the top clearance move is enabled.

```csharp
public static bool GetTopClearanceEnabled(this ComWrapper<ICamIpcBossProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetTopClearanceEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingCycle__"></a> GetTopClearanceEnabled\(ComWrapper<ICamIpcHoleProbingCycle\>\)

Whether the top clearance move is enabled.

```csharp
public static bool GetTopClearanceEnabled(this ComWrapper<ICamIpcHoleProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_GetTopClearanceEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle__"></a> GetTopClearanceEnabled\(ComWrapper<ICamIpcHoleProbingProtectedCycle\>\)

Whether the top clearance move is enabled.

```csharp
public static bool GetTopClearanceEnabled(this ComWrapper<ICamIpcHoleProbingProtectedCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetCenterPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle__STTypes_TST3DPoint_"></a> SetCenterPoint\(ComWrapper<ICamIpcBossProbingCycle\>, TST3DPoint\)

```csharp
public static void SetCenterPoint(this ComWrapper<ICamIpcBossProbingCycle> c, TST3DPoint v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)\>

`v` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetCenterPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingCycle__STTypes_TST3DPoint_"></a> SetCenterPoint\(ComWrapper<ICamIpcHoleProbingCycle\>, TST3DPoint\)

```csharp
public static void SetCenterPoint(this ComWrapper<ICamIpcHoleProbingCycle> c, TST3DPoint v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)\>

`v` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetCenterPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle__STTypes_TST3DPoint_"></a> SetCenterPoint\(ComWrapper<ICamIpcHoleProbingProtectedCycle\>, TST3DPoint\)

```csharp
public static void SetCenterPoint(this ComWrapper<ICamIpcHoleProbingProtectedCycle> c, TST3DPoint v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)\>

`v` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetCycleVariantIsAngular_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle__System_Double_System_Int32_System_Double_"></a> SetCycleVariantIsAngular\(ComWrapper<ICamIpcBossProbingCycle\>, double, int, double\)

Switch the cycle to angular (multi-touch) variant.

```csharp
public static void SetCycleVariantIsAngular(this ComWrapper<ICamIpcBossProbingCycle> c, double startAngle, int stepCnt, double angularStep)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)\>

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`stepCnt` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`angularStep` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetCycleVariantIsAngular_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingCycle__System_Double_System_Int32_System_Double_"></a> SetCycleVariantIsAngular\(ComWrapper<ICamIpcHoleProbingCycle\>, double, int, double\)

Switch the cycle to angular (multi-touch) variant.

```csharp
public static void SetCycleVariantIsAngular(this ComWrapper<ICamIpcHoleProbingCycle> c, double startAngle, int stepCnt, double angularStep)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)\>

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`stepCnt` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`angularStep` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetCycleVariantIsAngular_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle__System_Double_System_Int32_System_Double_"></a> SetCycleVariantIsAngular\(ComWrapper<ICamIpcHoleProbingProtectedCycle\>, double, int, double\)

Switch the cycle to angular (multi-touch) variant.

```csharp
public static void SetCycleVariantIsAngular(this ComWrapper<ICamIpcHoleProbingProtectedCycle> c, double startAngle, int stepCnt, double angularStep)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)\>

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`stepCnt` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`angularStep` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetCycleVariantIsRectangular_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle__"></a> SetCycleVariantIsRectangular\(ComWrapper<ICamIpcBossProbingCycle\>\)

Switch the cycle to rectangular (4-touch) variant.

```csharp
public static void SetCycleVariantIsRectangular(this ComWrapper<ICamIpcBossProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)\>

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetCycleVariantIsRectangular_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingCycle__"></a> SetCycleVariantIsRectangular\(ComWrapper<ICamIpcHoleProbingCycle\>\)

Switch the cycle to rectangular (4-touch) variant.

```csharp
public static void SetCycleVariantIsRectangular(this ComWrapper<ICamIpcHoleProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)\>

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetCycleVariantIsRectangular_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle__"></a> SetCycleVariantIsRectangular\(ComWrapper<ICamIpcHoleProbingProtectedCycle\>\)

Switch the cycle to rectangular (4-touch) variant.

```csharp
public static void SetCycleVariantIsRectangular(this ComWrapper<ICamIpcHoleProbingProtectedCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)\>

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetDepth_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle__System_Double_"></a> SetDepth\(ComWrapper<ICamIpcBossProbingCycle\>, double\)

```csharp
public static void SetDepth(this ComWrapper<ICamIpcBossProbingCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetDepth_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingCycle__System_Double_"></a> SetDepth\(ComWrapper<ICamIpcHoleProbingCycle\>, double\)

```csharp
public static void SetDepth(this ComWrapper<ICamIpcHoleProbingCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetDepth_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle__System_Double_"></a> SetDepth\(ComWrapper<ICamIpcHoleProbingProtectedCycle\>, double\)

```csharp
public static void SetDepth(this ComWrapper<ICamIpcHoleProbingProtectedCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle__System_Double_"></a> SetDiameter\(ComWrapper<ICamIpcBossProbingCycle\>, double\)

```csharp
public static void SetDiameter(this ComWrapper<ICamIpcBossProbingCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingCycle__System_Double_"></a> SetDiameter\(ComWrapper<ICamIpcHoleProbingCycle\>, double\)

```csharp
public static void SetDiameter(this ComWrapper<ICamIpcHoleProbingCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle__System_Double_"></a> SetDiameter\(ComWrapper<ICamIpcHoleProbingProtectedCycle\>, double\)

```csharp
public static void SetDiameter(this ComWrapper<ICamIpcHoleProbingProtectedCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetSideClearance_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle__System_Double_"></a> SetSideClearance\(ComWrapper<ICamIpcBossProbingCycle\>, double\)

```csharp
public static void SetSideClearance(this ComWrapper<ICamIpcBossProbingCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetSideClearance_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingCycle__System_Double_"></a> SetSideClearance\(ComWrapper<ICamIpcHoleProbingCycle\>, double\)

```csharp
public static void SetSideClearance(this ComWrapper<ICamIpcHoleProbingCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetSideClearance_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle__System_Double_"></a> SetSideClearance\(ComWrapper<ICamIpcHoleProbingProtectedCycle\>, double\)

```csharp
public static void SetSideClearance(this ComWrapper<ICamIpcHoleProbingProtectedCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle__System_Double_"></a> SetStock\(ComWrapper<ICamIpcBossProbingCycle\>, double\)

```csharp
public static void SetStock(this ComWrapper<ICamIpcBossProbingCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingCycle__System_Double_"></a> SetStock\(ComWrapper<ICamIpcHoleProbingCycle\>, double\)

```csharp
public static void SetStock(this ComWrapper<ICamIpcHoleProbingCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle__System_Double_"></a> SetStock\(ComWrapper<ICamIpcHoleProbingProtectedCycle\>, double\)

```csharp
public static void SetStock(this ComWrapper<ICamIpcHoleProbingProtectedCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetTargetPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle__STTypes_TST3DPoint_"></a> SetTargetPoint\(ComWrapper<ICamIpcBossProbingCycle\>, TST3DPoint\)

```csharp
public static void SetTargetPoint(this ComWrapper<ICamIpcBossProbingCycle> c, TST3DPoint v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)\>

`v` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetTargetPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingCycle__STTypes_TST3DPoint_"></a> SetTargetPoint\(ComWrapper<ICamIpcHoleProbingCycle\>, TST3DPoint\)

```csharp
public static void SetTargetPoint(this ComWrapper<ICamIpcHoleProbingCycle> c, TST3DPoint v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)\>

`v` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetTargetPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle__STTypes_TST3DPoint_"></a> SetTargetPoint\(ComWrapper<ICamIpcHoleProbingProtectedCycle\>, TST3DPoint\)

```csharp
public static void SetTargetPoint(this ComWrapper<ICamIpcHoleProbingProtectedCycle> c, TST3DPoint v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)\>

`v` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetTargetVector_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle__STTypes_TST3DPoint_"></a> SetTargetVector\(ComWrapper<ICamIpcBossProbingCycle\>, TST3DPoint\)

```csharp
public static void SetTargetVector(this ComWrapper<ICamIpcBossProbingCycle> c, TST3DPoint v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)\>

`v` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetTargetVector_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingCycle__STTypes_TST3DPoint_"></a> SetTargetVector\(ComWrapper<ICamIpcHoleProbingCycle\>, TST3DPoint\)

```csharp
public static void SetTargetVector(this ComWrapper<ICamIpcHoleProbingCycle> c, TST3DPoint v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)\>

`v` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetTargetVector_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle__STTypes_TST3DPoint_"></a> SetTargetVector\(ComWrapper<ICamIpcHoleProbingProtectedCycle\>, TST3DPoint\)

```csharp
public static void SetTargetVector(this ComWrapper<ICamIpcHoleProbingProtectedCycle> c, TST3DPoint v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)\>

`v` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetTopClearance_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle__System_Double_"></a> SetTopClearance\(ComWrapper<ICamIpcBossProbingCycle\>, double\)

```csharp
public static void SetTopClearance(this ComWrapper<ICamIpcBossProbingCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetTopClearance_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingCycle__System_Double_"></a> SetTopClearance\(ComWrapper<ICamIpcHoleProbingCycle\>, double\)

```csharp
public static void SetTopClearance(this ComWrapper<ICamIpcHoleProbingCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetTopClearance_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle__System_Double_"></a> SetTopClearance\(ComWrapper<ICamIpcHoleProbingProtectedCycle\>, double\)

```csharp
public static void SetTopClearance(this ComWrapper<ICamIpcHoleProbingProtectedCycle> c, double v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)\>

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetTopClearanceEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle__System_Boolean_"></a> SetTopClearanceEnabled\(ComWrapper<ICamIpcBossProbingCycle\>, bool\)

```csharp
public static void SetTopClearanceEnabled(this ComWrapper<ICamIpcBossProbingCycle> c, bool v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)\>

`v` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetTopClearanceEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingCycle__System_Boolean_"></a> SetTopClearanceEnabled\(ComWrapper<ICamIpcHoleProbingCycle\>, bool\)

```csharp
public static void SetTopClearanceEnabled(this ComWrapper<ICamIpcHoleProbingCycle> c, bool v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)\>

`v` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_BossHoleProbingCycleHelper_SetTopClearanceEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle__System_Boolean_"></a> SetTopClearanceEnabled\(ComWrapper<ICamIpcHoleProbingProtectedCycle\>, bool\)

```csharp
public static void SetTopClearanceEnabled(this ComWrapper<ICamIpcHoleProbingProtectedCycle> c, bool v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)\>

`v` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

