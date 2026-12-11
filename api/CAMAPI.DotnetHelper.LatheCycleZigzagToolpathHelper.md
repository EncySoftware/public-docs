# <a id="CAMAPI_DotnetHelper_LatheCycleZigzagToolpathHelper"></a> Class LatheCycleZigzagToolpathHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Throwing wrappers for the discriminated-union sub-blocks on
[ICamApiLatheCycleZigzagToolpath](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzagToolpath.md):
Multilayer (Count/Depth), ChipBreaking Repetition (Count/Depth) and
Return (Percent/Distance), Delay (Second/Revolution).

```csharp
public static class LatheCycleZigzagToolpathHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LatheCycleZigzagToolpathHelper](CAMAPI.DotnetHelper.LatheCycleZigzagToolpathHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagToolpathHelper_GetChipBreakingRepetitionIsCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath__"></a> GetChipBreakingRepetitionIsCount\(ComWrapper<ICamApiLatheCycleZigzagToolpath\>\)

```csharp
public static (bool IsActive, int Value) GetChipBreakingRepetitionIsCount(this ComWrapper<ICamApiLatheCycleZigzagToolpath> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzagToolpath](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzagToolpath.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.int32\-.isactive), [int](https://learn.microsoft.com/dotnet/api/system.int32) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.int32\-.value)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagToolpathHelper_GetChipBreakingRepetitionIsDepth_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath__"></a> GetChipBreakingRepetitionIsDepth\(ComWrapper<ICamApiLatheCycleZigzagToolpath\>\)

```csharp
public static (bool IsActive, double Value) GetChipBreakingRepetitionIsDepth(this ComWrapper<ICamApiLatheCycleZigzagToolpath> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzagToolpath](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzagToolpath.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.isactive), [double](https://learn.microsoft.com/dotnet/api/system.double) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.value)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagToolpathHelper_GetChipBreakingReturnIsDistance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath__"></a> GetChipBreakingReturnIsDistance\(ComWrapper<ICamApiLatheCycleZigzagToolpath\>\)

```csharp
public static (bool IsActive, double Value) GetChipBreakingReturnIsDistance(this ComWrapper<ICamApiLatheCycleZigzagToolpath> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzagToolpath](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzagToolpath.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.isactive), [double](https://learn.microsoft.com/dotnet/api/system.double) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.value)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagToolpathHelper_GetChipBreakingReturnIsPercent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath__"></a> GetChipBreakingReturnIsPercent\(ComWrapper<ICamApiLatheCycleZigzagToolpath\>\)

```csharp
public static (bool IsActive, int Value) GetChipBreakingReturnIsPercent(this ComWrapper<ICamApiLatheCycleZigzagToolpath> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzagToolpath](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzagToolpath.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.int32\-.isactive), [int](https://learn.microsoft.com/dotnet/api/system.int32) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.int32\-.value)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagToolpathHelper_GetDelayIsRevolution_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath__"></a> GetDelayIsRevolution\(ComWrapper<ICamApiLatheCycleZigzagToolpath\>\)

```csharp
public static (bool IsActive, double Value) GetDelayIsRevolution(this ComWrapper<ICamApiLatheCycleZigzagToolpath> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzagToolpath](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzagToolpath.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.isactive), [double](https://learn.microsoft.com/dotnet/api/system.double) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.value)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagToolpathHelper_GetDelayIsSecond_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath__"></a> GetDelayIsSecond\(ComWrapper<ICamApiLatheCycleZigzagToolpath\>\)

```csharp
public static (bool IsActive, double Value) GetDelayIsSecond(this ComWrapper<ICamApiLatheCycleZigzagToolpath> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzagToolpath](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzagToolpath.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.isactive), [double](https://learn.microsoft.com/dotnet/api/system.double) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.value)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagToolpathHelper_GetMultilayerIsCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath__"></a> GetMultilayerIsCount\(ComWrapper<ICamApiLatheCycleZigzagToolpath\>\)

```csharp
public static (bool IsActive, int Value) GetMultilayerIsCount(this ComWrapper<ICamApiLatheCycleZigzagToolpath> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzagToolpath](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzagToolpath.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.int32\-.isactive), [int](https://learn.microsoft.com/dotnet/api/system.int32) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.int32\-.value)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagToolpathHelper_GetMultilayerIsDepth_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath__"></a> GetMultilayerIsDepth\(ComWrapper<ICamApiLatheCycleZigzagToolpath\>\)

```csharp
public static (bool IsActive, double Value) GetMultilayerIsDepth(this ComWrapper<ICamApiLatheCycleZigzagToolpath> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzagToolpath](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzagToolpath.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.isactive), [double](https://learn.microsoft.com/dotnet/api/system.double) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.value)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagToolpathHelper_SetChipBreakingRepetitionIsCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath__System_Int32_"></a> SetChipBreakingRepetitionIsCount\(ComWrapper<ICamApiLatheCycleZigzagToolpath\>, int\)

```csharp
public static void SetChipBreakingRepetitionIsCount(this ComWrapper<ICamApiLatheCycleZigzagToolpath> com, int value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzagToolpath](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzagToolpath.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagToolpathHelper_SetChipBreakingRepetitionIsDepth_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath__System_Double_"></a> SetChipBreakingRepetitionIsDepth\(ComWrapper<ICamApiLatheCycleZigzagToolpath\>, double\)

```csharp
public static void SetChipBreakingRepetitionIsDepth(this ComWrapper<ICamApiLatheCycleZigzagToolpath> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzagToolpath](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzagToolpath.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagToolpathHelper_SetChipBreakingReturnIsDistance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath__System_Double_"></a> SetChipBreakingReturnIsDistance\(ComWrapper<ICamApiLatheCycleZigzagToolpath\>, double\)

```csharp
public static void SetChipBreakingReturnIsDistance(this ComWrapper<ICamApiLatheCycleZigzagToolpath> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzagToolpath](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzagToolpath.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagToolpathHelper_SetChipBreakingReturnIsPercent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath__System_Int32_"></a> SetChipBreakingReturnIsPercent\(ComWrapper<ICamApiLatheCycleZigzagToolpath\>, int\)

```csharp
public static void SetChipBreakingReturnIsPercent(this ComWrapper<ICamApiLatheCycleZigzagToolpath> com, int value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzagToolpath](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzagToolpath.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagToolpathHelper_SetDelayIsRevolution_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath__System_Double_"></a> SetDelayIsRevolution\(ComWrapper<ICamApiLatheCycleZigzagToolpath\>, double\)

```csharp
public static void SetDelayIsRevolution(this ComWrapper<ICamApiLatheCycleZigzagToolpath> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzagToolpath](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzagToolpath.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagToolpathHelper_SetDelayIsSecond_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath__System_Double_"></a> SetDelayIsSecond\(ComWrapper<ICamApiLatheCycleZigzagToolpath\>, double\)

```csharp
public static void SetDelayIsSecond(this ComWrapper<ICamApiLatheCycleZigzagToolpath> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzagToolpath](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzagToolpath.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagToolpathHelper_SetMultilayerIsCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath__System_Int32_"></a> SetMultilayerIsCount\(ComWrapper<ICamApiLatheCycleZigzagToolpath\>, int\)

```csharp
public static void SetMultilayerIsCount(this ComWrapper<ICamApiLatheCycleZigzagToolpath> com, int value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzagToolpath](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzagToolpath.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_LatheCycleZigzagToolpathHelper_SetMultilayerIsDepth_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath__System_Double_"></a> SetMultilayerIsDepth\(ComWrapper<ICamApiLatheCycleZigzagToolpath\>, double\)

```csharp
public static void SetMultilayerIsDepth(this ComWrapper<ICamApiLatheCycleZigzagToolpath> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleZigzagToolpath](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleZigzagToolpath.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

