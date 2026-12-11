# <a id="CAMAPI_DotnetHelper_LatheCycleCommonToolAnglesHelper"></a> Class LatheCycleCommonToolAnglesHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Throwing wrappers for the 7 ToolAnglesRestriction modes on
[ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md).

```csharp
public static class LatheCycleCommonToolAnglesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LatheCycleCommonToolAnglesHelper](CAMAPI.DotnetHelper.LatheCycleCommonToolAnglesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_LatheCycleCommonToolAnglesHelper_GetIsToolAnglesAbsolute_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon__"></a> GetIsToolAnglesAbsolute\(ComWrapper<ICamApiLatheCycleCommon\>\)

```csharp
public static (bool IsActive, TLatheToolAnglesAbsolute Data) GetIsToolAnglesAbsolute(this ComWrapper<ICamApiLatheCycleCommon> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformerlathetypes.tlathetoolanglesabsolute\-.isactive), [TLatheToolAnglesAbsolute](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesAbsolute.md) [Data](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformerlathetypes.tlathetoolanglesabsolute\-.data)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleCommonToolAnglesHelper_GetIsToolAnglesAll_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon__"></a> GetIsToolAnglesAll\(ComWrapper<ICamApiLatheCycleCommon\>\)

```csharp
public static (bool IsActive, TLatheToolAnglesAll Data) GetIsToolAnglesAll(this ComWrapper<ICamApiLatheCycleCommon> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformerlathetypes.tlathetoolanglesall\-.isactive), [TLatheToolAnglesAll](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesAll.md) [Data](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformerlathetypes.tlathetoolanglesall\-.data)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleCommonToolAnglesHelper_GetIsToolAnglesFlat_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon__"></a> GetIsToolAnglesFlat\(ComWrapper<ICamApiLatheCycleCommon\>\)

```csharp
public static (bool IsActive, TLatheToolAnglesFlat Data) GetIsToolAnglesFlat(this ComWrapper<ICamApiLatheCycleCommon> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformerlathetypes.tlathetoolanglesflat\-.isactive), [TLatheToolAnglesFlat](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesFlat.md) [Data](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformerlathetypes.tlathetoolanglesflat\-.data)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleCommonToolAnglesHelper_GetIsToolAnglesGroove_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon__"></a> GetIsToolAnglesGroove\(ComWrapper<ICamApiLatheCycleCommon\>\)

```csharp
public static (bool IsActive, TLatheToolAnglesGroove Data) GetIsToolAnglesGroove(this ComWrapper<ICamApiLatheCycleCommon> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformerlathetypes.tlathetoolanglesgroove\-.isactive), [TLatheToolAnglesGroove](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesGroove.md) [Data](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformerlathetypes.tlathetoolanglesgroove\-.data)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleCommonToolAnglesHelper_GetIsToolAnglesOff_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon__"></a> GetIsToolAnglesOff\(ComWrapper<ICamApiLatheCycleCommon\>\)

```csharp
public static (bool IsActive, TLatheToolAnglesOff Data) GetIsToolAnglesOff(this ComWrapper<ICamApiLatheCycleCommon> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformerlathetypes.tlathetoolanglesoff\-.isactive), [TLatheToolAnglesOff](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesOff.md) [Data](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformerlathetypes.tlathetoolanglesoff\-.data)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleCommonToolAnglesHelper_GetIsToolAnglesSteeply_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon__"></a> GetIsToolAnglesSteeply\(ComWrapper<ICamApiLatheCycleCommon\>\)

```csharp
public static (bool IsActive, TLatheToolAnglesSteeply Data) GetIsToolAnglesSteeply(this ComWrapper<ICamApiLatheCycleCommon> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformerlathetypes.tlathetoolanglessteeply\-.isactive), [TLatheToolAnglesSteeply](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesSteeply.md) [Data](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformerlathetypes.tlathetoolanglessteeply\-.data)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleCommonToolAnglesHelper_GetIsToolAnglesWithoutPlunge_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon__"></a> GetIsToolAnglesWithoutPlunge\(ComWrapper<ICamApiLatheCycleCommon\>\)

```csharp
public static (bool IsActive, TLatheToolAnglesWithoutPlunge Data) GetIsToolAnglesWithoutPlunge(this ComWrapper<ICamApiLatheCycleCommon> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformerlathetypes.tlathetoolangleswithoutplunge\-.isactive), [TLatheToolAnglesWithoutPlunge](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesWithoutPlunge.md) [Data](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformerlathetypes.tlathetoolangleswithoutplunge\-.data)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleCommonToolAnglesHelper_SetToolAnglesAbsolute_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon__CAMAPI_ModelFormerLatheTypes_TLatheToolAnglesAbsolute_"></a> SetToolAnglesAbsolute\(ComWrapper<ICamApiLatheCycleCommon\>, TLatheToolAnglesAbsolute\)

```csharp
public static void SetToolAnglesAbsolute(this ComWrapper<ICamApiLatheCycleCommon> com, TLatheToolAnglesAbsolute data)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)\>

`data` [TLatheToolAnglesAbsolute](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesAbsolute.md)

### <a id="CAMAPI_DotnetHelper_LatheCycleCommonToolAnglesHelper_SetToolAnglesAll_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon__CAMAPI_ModelFormerLatheTypes_TLatheToolAnglesAll_"></a> SetToolAnglesAll\(ComWrapper<ICamApiLatheCycleCommon\>, TLatheToolAnglesAll\)

```csharp
public static void SetToolAnglesAll(this ComWrapper<ICamApiLatheCycleCommon> com, TLatheToolAnglesAll data)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)\>

`data` [TLatheToolAnglesAll](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesAll.md)

### <a id="CAMAPI_DotnetHelper_LatheCycleCommonToolAnglesHelper_SetToolAnglesFlat_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon__CAMAPI_ModelFormerLatheTypes_TLatheToolAnglesFlat_"></a> SetToolAnglesFlat\(ComWrapper<ICamApiLatheCycleCommon\>, TLatheToolAnglesFlat\)

```csharp
public static void SetToolAnglesFlat(this ComWrapper<ICamApiLatheCycleCommon> com, TLatheToolAnglesFlat data)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)\>

`data` [TLatheToolAnglesFlat](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesFlat.md)

### <a id="CAMAPI_DotnetHelper_LatheCycleCommonToolAnglesHelper_SetToolAnglesGroove_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon__CAMAPI_ModelFormerLatheTypes_TLatheToolAnglesGroove_"></a> SetToolAnglesGroove\(ComWrapper<ICamApiLatheCycleCommon\>, TLatheToolAnglesGroove\)

```csharp
public static void SetToolAnglesGroove(this ComWrapper<ICamApiLatheCycleCommon> com, TLatheToolAnglesGroove data = default)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)\>

`data` [TLatheToolAnglesGroove](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesGroove.md)

### <a id="CAMAPI_DotnetHelper_LatheCycleCommonToolAnglesHelper_SetToolAnglesOff_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon__CAMAPI_ModelFormerLatheTypes_TLatheToolAnglesOff_"></a> SetToolAnglesOff\(ComWrapper<ICamApiLatheCycleCommon\>, TLatheToolAnglesOff\)

```csharp
public static void SetToolAnglesOff(this ComWrapper<ICamApiLatheCycleCommon> com, TLatheToolAnglesOff data = default)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)\>

`data` [TLatheToolAnglesOff](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesOff.md)

### <a id="CAMAPI_DotnetHelper_LatheCycleCommonToolAnglesHelper_SetToolAnglesSteeply_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon__CAMAPI_ModelFormerLatheTypes_TLatheToolAnglesSteeply_"></a> SetToolAnglesSteeply\(ComWrapper<ICamApiLatheCycleCommon\>, TLatheToolAnglesSteeply\)

```csharp
public static void SetToolAnglesSteeply(this ComWrapper<ICamApiLatheCycleCommon> com, TLatheToolAnglesSteeply data)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)\>

`data` [TLatheToolAnglesSteeply](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesSteeply.md)

### <a id="CAMAPI_DotnetHelper_LatheCycleCommonToolAnglesHelper_SetToolAnglesWithoutPlunge_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon__CAMAPI_ModelFormerLatheTypes_TLatheToolAnglesWithoutPlunge_"></a> SetToolAnglesWithoutPlunge\(ComWrapper<ICamApiLatheCycleCommon\>, TLatheToolAnglesWithoutPlunge\)

```csharp
public static void SetToolAnglesWithoutPlunge(this ComWrapper<ICamApiLatheCycleCommon> com, TLatheToolAnglesWithoutPlunge data = default)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)\>

`data` [TLatheToolAnglesWithoutPlunge](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesWithoutPlunge.md)

