# <a id="CAMAPI_DotnetHelper_LatheCycleGrooveBackOffHelper"></a> Class LatheCycleGrooveBackOffHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Throwing wrappers for the BackOff discriminated-union group on
[ICamApiLatheCycleGrooveBackOff](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleGrooveBackOff.md).

```csharp
public static class LatheCycleGrooveBackOffHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LatheCycleGrooveBackOffHelper](CAMAPI.DotnetHelper.LatheCycleGrooveBackOffHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_LatheCycleGrooveBackOffHelper_GetBackOffIsDistance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGrooveBackOff__"></a> GetBackOffIsDistance\(ComWrapper<ICamApiLatheCycleGrooveBackOff\>\)

```csharp
public static (bool IsActive, double Value) GetBackOffIsDistance(this ComWrapper<ICamApiLatheCycleGrooveBackOff> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleGrooveBackOff](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleGrooveBackOff.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.isactive), [double](https://learn.microsoft.com/dotnet/api/system.double) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.value)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleGrooveBackOffHelper_GetBackOffIsPercent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGrooveBackOff__"></a> GetBackOffIsPercent\(ComWrapper<ICamApiLatheCycleGrooveBackOff\>\)

```csharp
public static (bool IsActive, double Value) GetBackOffIsPercent(this ComWrapper<ICamApiLatheCycleGrooveBackOff> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleGrooveBackOff](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleGrooveBackOff.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.isactive), [double](https://learn.microsoft.com/dotnet/api/system.double) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.double\-.value)\)

### <a id="CAMAPI_DotnetHelper_LatheCycleGrooveBackOffHelper_SetBackOffIsDistance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGrooveBackOff__System_Double_"></a> SetBackOffIsDistance\(ComWrapper<ICamApiLatheCycleGrooveBackOff\>, double\)

```csharp
public static void SetBackOffIsDistance(this ComWrapper<ICamApiLatheCycleGrooveBackOff> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleGrooveBackOff](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleGrooveBackOff.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_LatheCycleGrooveBackOffHelper_SetBackOffIsPercent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGrooveBackOff__System_Double_"></a> SetBackOffIsPercent\(ComWrapper<ICamApiLatheCycleGrooveBackOff\>, double\)

```csharp
public static void SetBackOffIsPercent(this ComWrapper<ICamApiLatheCycleGrooveBackOff> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleGrooveBackOff](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleGrooveBackOff.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

