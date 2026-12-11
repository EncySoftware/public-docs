# <a id="CAMAPI_DotnetHelper_Curve2DModelItemWithBridgesHelper"></a> Class Curve2DModelItemWithBridgesHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCurve2DModelItemWithBridges](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItemWithBridges.md) —
mixin on a 2D curve model item giving typed access to the list of bridges
(tabs) placed on this curve. Obtain via [AsWithBridges(ComWrapper\<ICamApiModelItem\>)](CAMAPI.DotnetHelper.Curve2DModelItemWithBridgesHelper.md#CAMAPI_DotnetHelper_Curve2DModelItemWithBridgesHelper_AsWithBridges_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItem__) from
an [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md) returned by the curve2D former.
Implemented by TCurveOpAddInfo.

```csharp
public static class Curve2DModelItemWithBridgesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Curve2DModelItemWithBridgesHelper](CAMAPI.DotnetHelper.Curve2DModelItemWithBridgesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemWithBridgesHelper_AddBridge_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItemWithBridges__System_Double_"></a> AddBridge\(ComWrapper<ICamApiCurve2DModelItemWithBridges\>, double\)

Append a new bridge at the given Position (percent along curve, 0..100)
with size/height = By default. Returns the new bridge wrapper.

```csharp
public static ComWrapper<ICamApiCurveBridgeModelItem> AddBridge(this ComWrapper<ICamApiCurve2DModelItemWithBridges> com, double position)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItemWithBridges](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItemWithBridges.md)\>

`position` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurveBridgeModelItem](CAMAPI.ModelFormerTypes.ICamApiCurveBridgeModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemWithBridgesHelper_AsWithBridges_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItem__"></a> AsWithBridges\(ComWrapper<ICamApiModelItem\>\)

QueryInterface on a generic [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md) that is a 2D curve item.
Check <code>.IsNull</code> if the item does not support bridges (i.e. it is not a curve
on a TSTCurveOp descendant).

```csharp
public static ComWrapper<ICamApiCurve2DModelItemWithBridges> AsWithBridges(this ComWrapper<ICamApiModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItemWithBridges](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItemWithBridges.md)\>

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemWithBridgesHelper_BridgesCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItemWithBridges__"></a> BridgesCount\(ComWrapper<ICamApiCurve2DModelItemWithBridges\>\)

Number of bridges currently placed on this curve.

```csharp
public static int BridgesCount(this ComWrapper<ICamApiCurve2DModelItemWithBridges> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItemWithBridges](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItemWithBridges.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemWithBridgesHelper_ClearBridges_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItemWithBridges__"></a> ClearBridges\(ComWrapper<ICamApiCurve2DModelItemWithBridges\>\)

Remove all bridges from this curve. Equivalent of ClearBridges(true)
on the former for a single curve.

```csharp
public static void ClearBridges(this ComWrapper<ICamApiCurve2DModelItemWithBridges> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItemWithBridges](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItemWithBridges.md)\>

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemWithBridgesHelper_DeleteBridge_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItemWithBridges__System_Int32_"></a> DeleteBridge\(ComWrapper<ICamApiCurve2DModelItemWithBridges\>, int\)

Remove the bridge at the given 0-based index.

```csharp
public static void DeleteBridge(this ComWrapper<ICamApiCurve2DModelItemWithBridges> com, int index)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItemWithBridges](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItemWithBridges.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemWithBridgesHelper_GetBridge_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItemWithBridges__System_Int32_"></a> GetBridge\(ComWrapper<ICamApiCurve2DModelItemWithBridges\>, int\)

Get bridge by 0-based index. Throws if index is out of range.

```csharp
public static ComWrapper<ICamApiCurveBridgeModelItem> GetBridge(this ComWrapper<ICamApiCurve2DModelItemWithBridges> com, int index)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItemWithBridges](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItemWithBridges.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurveBridgeModelItem](CAMAPI.ModelFormerTypes.ICamApiCurveBridgeModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_Curve2DModelItemWithBridgesHelper_InverseBridges_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItemWithBridges__"></a> InverseBridges\(ComWrapper<ICamApiCurve2DModelItemWithBridges\>\)

Reverse bridge order and mirror each Position to 100-Position.
Matches UI "invert curve" behavior.

```csharp
public static void InverseBridges(this ComWrapper<ICamApiCurve2DModelItemWithBridges> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve2DModelItemWithBridges](CAMAPI.ModelFormerTypes.ICamApiCurve2DModelItemWithBridges.md)\>

