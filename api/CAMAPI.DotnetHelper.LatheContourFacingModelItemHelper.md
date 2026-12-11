# <a id="CAMAPI_DotnetHelper_LatheContourFacingModelItemHelper"></a> Class LatheContourFacingModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiLatheContourFacingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiLatheContourFacingModelItem.md).

```csharp
public static class LatheContourFacingModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LatheContourFacingModelItemHelper](CAMAPI.DotnetHelper.LatheContourFacingModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_LatheContourFacingModelItemHelper_FirstFacingItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> FirstFacingItem\(ComWrapper<ICamApiModelFormer\>\)

Find the first [ICamApiLatheContourFacingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiLatheContourFacingModelItem.md) in a model former.
Returns a null wrapper (IsNull == true) when none is present.

```csharp
public static ComWrapper<ICamApiLatheContourFacingModelItem> FirstFacingItem(this ComWrapper<ICamApiModelFormer> mfCom)
```

#### Parameters

`mfCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheContourFacingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiLatheContourFacingModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_LatheContourFacingModelItemHelper_GetActiveCycleAs__1_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheContourFacingModelItem__"></a> GetActiveCycleAs<T\>\(ComWrapper<ICamApiLatheContourFacingModelItem\>\)

Read the active cycle and cast it to the requested cycle interface (Profile,
OffsetLegacy, OffsetRoughing, Common, Leads, OverrideFeeds, ChipBreakingDwell).
Returns null when the cycle does not implement <code class="typeparamref">T</code> — for
instance, asking for ICamApiLatheCycleProfile while OffsetRoughing is active.

```csharp
public static ComWrapper<T> GetActiveCycleAs<T>(this ComWrapper<ICamApiLatheContourFacingModelItem> itemCom) where T : class
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheContourFacingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiLatheContourFacingModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<T\>

#### Type Parameters

`T` 

### <a id="CAMAPI_DotnetHelper_LatheContourFacingModelItemHelper_GetCommon_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheContourFacingModelItem__"></a> GetCommon\(ComWrapper<ICamApiLatheContourFacingModelItem\>\)

Common tab parameters (MachiningSide, RoundingRadius, ToolAngles, etc.).
Always valid regardless of active cycle type.

```csharp
public static ComWrapper<ICamApiLatheCycleCommon> GetCommon(this ComWrapper<ICamApiLatheContourFacingModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheContourFacingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiLatheContourFacingModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)\>

### <a id="CAMAPI_DotnetHelper_LatheContourFacingModelItemHelper_GetLeads_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheContourFacingModelItem__"></a> GetLeads\(ComWrapper<ICamApiLatheContourFacingModelItem\>\)

Leads tab parameters (Approach, Engage, Retract).
Always valid regardless of active cycle type.

```csharp
public static ComWrapper<ICamApiLatheCycleLeads> GetLeads(this ComWrapper<ICamApiLatheContourFacingModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheContourFacingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiLatheContourFacingModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleLeads](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleLeads.md)\>

### <a id="CAMAPI_DotnetHelper_LatheContourFacingModelItemHelper_GetOverrideFeeds_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheContourFacingModelItem__"></a> GetOverrideFeeds\(ComWrapper<ICamApiLatheContourFacingModelItem\>\)

Override feeds parameters.
Always valid regardless of active cycle type.

```csharp
public static ComWrapper<ICamApiLatheCycleOverrideFeeds> GetOverrideFeeds(this ComWrapper<ICamApiLatheContourFacingModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheContourFacingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiLatheContourFacingModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleOverrideFeeds](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleOverrideFeeds.md)\>

### <a id="CAMAPI_DotnetHelper_LatheContourFacingModelItemHelper_LastFacingItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> LastFacingItem\(ComWrapper<ICamApiModelFormer\>\)

Find the last [ICamApiLatheContourFacingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiLatheContourFacingModelItem.md) in a model former.
Useful after reload because the former typically also exposes a default/template
Facing item at index 0; user-added items follow.

```csharp
public static ComWrapper<ICamApiLatheContourFacingModelItem> LastFacingItem(this ComWrapper<ICamApiModelFormer> mfCom)
```

#### Parameters

`mfCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheContourFacingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiLatheContourFacingModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_LatheContourFacingModelItemHelper_SetActiveCycle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheContourFacingModelItem__CAMAPI_ModelFormerLatheTypes_TLatheContourCycleType_"></a> SetActiveCycle\(ComWrapper<ICamApiLatheContourFacingModelItem\>, TLatheContourCycleType\)

Switch the active cycle. ActiveCycle is rebuilt to the new type with default values.

```csharp
public static void SetActiveCycle(this ComWrapper<ICamApiLatheContourFacingModelItem> itemCom, TLatheContourCycleType cycleType)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheContourFacingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiLatheContourFacingModelItem.md)\>

`cycleType` [TLatheContourCycleType](CAMAPI.ModelFormerLatheTypes.TLatheContourCycleType.md)

