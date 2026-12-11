# <a id="CAMAPI_DotnetHelper_LatheCycleZigzagGrooveStepHelper"></a> Class LatheCycleZigzagGrooveStepHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Throwing wrappers for the groove-style RoughStep + AdjustStep discriminated-union
groups on [ICamApiLatheCycleZigzag](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzag.md).

```csharp
public static class LatheCycleZigzagGrooveStepHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LatheCycleZigzagGrooveStepHelper](CAMAPI.DotnetHelper.LatheCycleZigzagGrooveStepHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagGrooveStepHelper_GetAdjustStepIsDistance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag__"></a> GetAdjustStepIsDistance\(ComWrapper<ICamApiLatheCycleZigzag\>\)

```csharp
public static (bool IsActive, double Value) GetAdjustStepIsDistance(this ComWrapper<ICamApiLatheCycleZigzag> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzag](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzag.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.isactive), [double](https://learn.microsoft.com/dotnet/api/system.double) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.value)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagGrooveStepHelper_GetAdjustStepIsPercent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag__"></a> GetAdjustStepIsPercent\(ComWrapper<ICamApiLatheCycleZigzag\>\)

```csharp
public static (bool IsActive, double Value) GetAdjustStepIsPercent(this ComWrapper<ICamApiLatheCycleZigzag> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzag](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzag.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.isactive), [double](https://learn.microsoft.com/dotnet/api/system.double) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.value)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagGrooveStepHelper_GetRoughStepIsDistance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag__"></a> GetRoughStepIsDistance\(ComWrapper<ICamApiLatheCycleZigzag\>\)

```csharp
public static (bool IsActive, double Value) GetRoughStepIsDistance(this ComWrapper<ICamApiLatheCycleZigzag> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzag](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzag.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.isactive), [double](https://learn.microsoft.com/dotnet/api/system.double) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.value)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagGrooveStepHelper_GetRoughStepIsPercent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag__"></a> GetRoughStepIsPercent\(ComWrapper<ICamApiLatheCycleZigzag\>\)

```csharp
public static (bool IsActive, double Value) GetRoughStepIsPercent(this ComWrapper<ICamApiLatheCycleZigzag> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzag](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzag.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.isactive), [double](https://learn.microsoft.com/dotnet/api/system.double) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.value)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagGrooveStepHelper_SetAdjustStepIsDistance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag__System_Double_"></a> SetAdjustStepIsDistance\(ComWrapper<ICamApiLatheCycleZigzag\>, double\)

```csharp
public static void SetAdjustStepIsDistance(this ComWrapper<ICamApiLatheCycleZigzag> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzag](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzag.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagGrooveStepHelper_SetAdjustStepIsPercent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag__System_Double_"></a> SetAdjustStepIsPercent\(ComWrapper<ICamApiLatheCycleZigzag\>, double\)

```csharp
public static void SetAdjustStepIsPercent(this ComWrapper<ICamApiLatheCycleZigzag> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzag](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzag.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagGrooveStepHelper_SetRoughStepIsDistance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag__System_Double_"></a> SetRoughStepIsDistance\(ComWrapper<ICamApiLatheCycleZigzag\>, double\)

```csharp
public static void SetRoughStepIsDistance(this ComWrapper<ICamApiLatheCycleZigzag> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzag](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzag.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagGrooveStepHelper_SetRoughStepIsPercent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag__System_Double_"></a> SetRoughStepIsPercent\(ComWrapper<ICamApiLatheCycleZigzag\>, double\)

```csharp
public static void SetRoughStepIsPercent(this ComWrapper<ICamApiLatheCycleZigzag> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzag](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzag.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

