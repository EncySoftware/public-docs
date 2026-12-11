# <a id="CAMAPI_DotnetHelper_CommonTurningModelItemHelper"></a> Class CommonTurningModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCommonTurningModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonTurningModelItem.md).

```csharp
public static class CommonTurningModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CommonTurningModelItemHelper](CAMAPI.DotnetHelper.CommonTurningModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CommonTurningModelItemHelper_FirstTurningItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> FirstTurningItem\(ComWrapper<ICamApiModelFormer\>\)

Find the first [ICamApiCommonTurningModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonTurningModelItem.md) in a model former.
Returns a null wrapper (IsNull == true) when none is present.

```csharp
public static ComWrapper<ICamApiCommonTurningModelItem> FirstTurningItem(this ComWrapper<ICamApiModelFormer> mfCom)
```

#### Parameters

`mfCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCommonTurningModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonTurningModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_CommonTurningModelItemHelper_GetActiveCycleAs__1_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiCommonTurningModelItem__"></a> GetActiveCycleAs<T\>\(ComWrapper<ICamApiCommonTurningModelItem\>\)

Read the active cycle and cast it to the requested cycle interface (Profile,
OffsetRoughing, RoughingAdvanced, Roughing, Zigzag, Common, Leads, OverrideFeeds).
Returns null when the active cycle does not implement <code class="typeparamref">T</code>.

```csharp
public static ComWrapper<T> GetActiveCycleAs<T>(this ComWrapper<ICamApiCommonTurningModelItem> itemCom) where T : class
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCommonTurningModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonTurningModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<T\>

#### Type Parameters

`T` 

### <a id="CAMAPI_DotnetHelper_CommonTurningModelItemHelper_GetCommon_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiCommonTurningModelItem__"></a> GetCommon\(ComWrapper<ICamApiCommonTurningModelItem\>\)

Common tab parameters (MachiningSide, RoundingRadius, ToolAngles, etc.).
Always valid regardless of active cycle type.

```csharp
public static ComWrapper<ICamApiLatheCycleCommon> GetCommon(this ComWrapper<ICamApiCommonTurningModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCommonTurningModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonTurningModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)\>

### <a id="CAMAPI_DotnetHelper_CommonTurningModelItemHelper_GetLeads_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiCommonTurningModelItem__"></a> GetLeads\(ComWrapper<ICamApiCommonTurningModelItem\>\)

Leads tab parameters (Approach, Engage, Retract).
Always valid regardless of active cycle type.

```csharp
public static ComWrapper<ICamApiLatheCycleLeads> GetLeads(this ComWrapper<ICamApiCommonTurningModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCommonTurningModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonTurningModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleLeads](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleLeads.md)\>

### <a id="CAMAPI_DotnetHelper_CommonTurningModelItemHelper_GetOverrideFeeds_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiCommonTurningModelItem__"></a> GetOverrideFeeds\(ComWrapper<ICamApiCommonTurningModelItem\>\)

Override feeds parameters.
Always valid regardless of active cycle type.

```csharp
public static ComWrapper<ICamApiLatheCycleOverrideFeeds> GetOverrideFeeds(this ComWrapper<ICamApiCommonTurningModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCommonTurningModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonTurningModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleOverrideFeeds](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleOverrideFeeds.md)\>

### <a id="CAMAPI_DotnetHelper_CommonTurningModelItemHelper_LastTurningItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> LastTurningItem\(ComWrapper<ICamApiModelFormer\>\)

Find the last [ICamApiCommonTurningModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonTurningModelItem.md) in a model former.

```csharp
public static ComWrapper<ICamApiCommonTurningModelItem> LastTurningItem(this ComWrapper<ICamApiModelFormer> mfCom)
```

#### Parameters

`mfCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCommonTurningModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonTurningModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_CommonTurningModelItemHelper_SetActiveCycle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiCommonTurningModelItem__CAMAPI_ModelFormerLatheTypes_TLatheContourCycleType_"></a> SetActiveCycle\(ComWrapper<ICamApiCommonTurningModelItem\>, TLatheContourCycleType\)

Switch the active cycle. ActiveCycle is rebuilt to the new type with default values.
Accepts: lcctProfile, lcctOffsetLegacy, lcctOffsetRoughing, lcctRoughingAdvanced,
lcctRoughing, lcctZigzag.

```csharp
public static void SetActiveCycle(this ComWrapper<ICamApiCommonTurningModelItem> itemCom, TLatheContourCycleType cycleType)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCommonTurningModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonTurningModelItem.md)\>

`cycleType` [TLatheContourCycleType](CAMAPI.ModelFormerLatheTypes.TLatheContourCycleType.md)

