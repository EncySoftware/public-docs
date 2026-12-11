# <a id="CAMAPI_DotnetHelper_LatheCycleGrooveHelper"></a> Class LatheCycleGrooveHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Throwing wrappers for the discriminated-union groups on
[ICamApiLatheCycleGroove](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleGroove.md): MaxScallop (Distance/Percent),
RoughStep (Distance/Percent), and AdjustStep (Distance/Percent).

```csharp
public static class LatheCycleGrooveHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LatheCycleGrooveHelper](CAMAPI.DotnetHelper.LatheCycleGrooveHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_LatheCycleGrooveHelper_GetAdjustStepIsDistance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove__"></a> GetAdjustStepIsDistance\(ComWrapper<ICamApiLatheCycleGroove\>\)

```csharp
public static (bool IsActive, double Value) GetAdjustStepIsDistance(this ComWrapper<ICamApiLatheCycleGroove> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleGroove](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleGroove.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.isactive), [double](https://learn.microsoft.com/dotnet/api/system.double) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.value)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleGrooveHelper_GetAdjustStepIsPercent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove__"></a> GetAdjustStepIsPercent\(ComWrapper<ICamApiLatheCycleGroove\>\)

```csharp
public static (bool IsActive, double Value) GetAdjustStepIsPercent(this ComWrapper<ICamApiLatheCycleGroove> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleGroove](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleGroove.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.isactive), [double](https://learn.microsoft.com/dotnet/api/system.double) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.value)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleGrooveHelper_GetMaxScallopIsDistance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove__"></a> GetMaxScallopIsDistance\(ComWrapper<ICamApiLatheCycleGroove\>\)

```csharp
public static (bool IsActive, double Value) GetMaxScallopIsDistance(this ComWrapper<ICamApiLatheCycleGroove> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleGroove](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleGroove.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.isactive), [double](https://learn.microsoft.com/dotnet/api/system.double) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.value)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleGrooveHelper_GetMaxScallopIsPercent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove__"></a> GetMaxScallopIsPercent\(ComWrapper<ICamApiLatheCycleGroove\>\)

```csharp
public static (bool IsActive, double Value) GetMaxScallopIsPercent(this ComWrapper<ICamApiLatheCycleGroove> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleGroove](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleGroove.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.isactive), [double](https://learn.microsoft.com/dotnet/api/system.double) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.value)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleGrooveHelper_GetRoughStepIsDistance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove__"></a> GetRoughStepIsDistance\(ComWrapper<ICamApiLatheCycleGroove\>\)

```csharp
public static (bool IsActive, double Value) GetRoughStepIsDistance(this ComWrapper<ICamApiLatheCycleGroove> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleGroove](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleGroove.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.isactive), [double](https://learn.microsoft.com/dotnet/api/system.double) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.value)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleGrooveHelper_GetRoughStepIsPercent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove__"></a> GetRoughStepIsPercent\(ComWrapper<ICamApiLatheCycleGroove\>\)

```csharp
public static (bool IsActive, double Value) GetRoughStepIsPercent(this ComWrapper<ICamApiLatheCycleGroove> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleGroove](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleGroove.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.isactive), [double](https://learn.microsoft.com/dotnet/api/system.double) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.value)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleGrooveHelper_SetAdjustStepIsDistance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove__System_Double_"></a> SetAdjustStepIsDistance\(ComWrapper<ICamApiLatheCycleGroove\>, double\)

```csharp
public static void SetAdjustStepIsDistance(this ComWrapper<ICamApiLatheCycleGroove> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleGroove](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleGroove.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_LatheCycleGrooveHelper_SetAdjustStepIsPercent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove__System_Double_"></a> SetAdjustStepIsPercent\(ComWrapper<ICamApiLatheCycleGroove\>, double\)

```csharp
public static void SetAdjustStepIsPercent(this ComWrapper<ICamApiLatheCycleGroove> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleGroove](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleGroove.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_LatheCycleGrooveHelper_SetMaxScallopIsDistance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove__System_Double_"></a> SetMaxScallopIsDistance\(ComWrapper<ICamApiLatheCycleGroove\>, double\)

```csharp
public static void SetMaxScallopIsDistance(this ComWrapper<ICamApiLatheCycleGroove> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleGroove](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleGroove.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_LatheCycleGrooveHelper_SetMaxScallopIsPercent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove__System_Double_"></a> SetMaxScallopIsPercent\(ComWrapper<ICamApiLatheCycleGroove\>, double\)

```csharp
public static void SetMaxScallopIsPercent(this ComWrapper<ICamApiLatheCycleGroove> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleGroove](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleGroove.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_LatheCycleGrooveHelper_SetRoughStepIsDistance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove__System_Double_"></a> SetRoughStepIsDistance\(ComWrapper<ICamApiLatheCycleGroove\>, double\)

```csharp
public static void SetRoughStepIsDistance(this ComWrapper<ICamApiLatheCycleGroove> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleGroove](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleGroove.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_LatheCycleGrooveHelper_SetRoughStepIsPercent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove__System_Double_"></a> SetRoughStepIsPercent\(ComWrapper<ICamApiLatheCycleGroove\>, double\)

```csharp
public static void SetRoughStepIsPercent(this ComWrapper<ICamApiLatheCycleGroove> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleGroove](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleGroove.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

