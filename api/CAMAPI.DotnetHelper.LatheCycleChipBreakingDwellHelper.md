# <a id="CAMAPI_DotnetHelper_LatheCycleChipBreakingDwellHelper"></a> Class LatheCycleChipBreakingDwellHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Throwing wrappers for the Dwell discriminated-union group on
[ICamApiLatheCycleChipBreakingDwell](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleChipBreakingDwell.md).

```csharp
public static class LatheCycleChipBreakingDwellHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LatheCycleChipBreakingDwellHelper](CAMAPI.DotnetHelper.LatheCycleChipBreakingDwellHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_LatheCycleChipBreakingDwellHelper_GetDwellIsOff_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleChipBreakingDwell__"></a> GetDwellIsOff\(ComWrapper<ICamApiLatheCycleChipBreakingDwell\>\)

```csharp
public static bool GetDwellIsOff(this ComWrapper<ICamApiLatheCycleChipBreakingDwell> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleChipBreakingDwell](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleChipBreakingDwell.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_LatheCycleChipBreakingDwellHelper_GetDwellIsRevolution_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleChipBreakingDwell__"></a> GetDwellIsRevolution\(ComWrapper<ICamApiLatheCycleChipBreakingDwell\>\)

```csharp
public static (bool IsActive, double Value) GetDwellIsRevolution(this ComWrapper<ICamApiLatheCycleChipBreakingDwell> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleChipBreakingDwell](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleChipBreakingDwell.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.isactive), [double](https://learn.microsoft.com/dotnet/api/system.double) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.value)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleChipBreakingDwellHelper_GetDwellIsSecond_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleChipBreakingDwell__"></a> GetDwellIsSecond\(ComWrapper<ICamApiLatheCycleChipBreakingDwell\>\)

```csharp
public static (bool IsActive, double Value) GetDwellIsSecond(this ComWrapper<ICamApiLatheCycleChipBreakingDwell> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleChipBreakingDwell](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleChipBreakingDwell.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.isactive), [double](https://learn.microsoft.com/dotnet/api/system.double) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.value)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleChipBreakingDwellHelper_SetDwellIsOff_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleChipBreakingDwell__"></a> SetDwellIsOff\(ComWrapper<ICamApiLatheCycleChipBreakingDwell\>\)

```csharp
public static void SetDwellIsOff(this ComWrapper<ICamApiLatheCycleChipBreakingDwell> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleChipBreakingDwell](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleChipBreakingDwell.md)\>

### <a id="CAMAPI_DotnetHelper_LatheCycleChipBreakingDwellHelper_SetDwellIsRevolution_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleChipBreakingDwell__System_Double_"></a> SetDwellIsRevolution\(ComWrapper<ICamApiLatheCycleChipBreakingDwell\>, double\)

```csharp
public static void SetDwellIsRevolution(this ComWrapper<ICamApiLatheCycleChipBreakingDwell> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleChipBreakingDwell](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleChipBreakingDwell.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_LatheCycleChipBreakingDwellHelper_SetDwellIsSecond_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleChipBreakingDwell__System_Double_"></a> SetDwellIsSecond\(ComWrapper<ICamApiLatheCycleChipBreakingDwell\>, double\)

```csharp
public static void SetDwellIsSecond(this ComWrapper<ICamApiLatheCycleChipBreakingDwell> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleChipBreakingDwell](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleChipBreakingDwell.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

