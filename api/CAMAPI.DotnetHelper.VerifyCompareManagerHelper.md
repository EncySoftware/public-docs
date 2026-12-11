# <a id="CAMAPI_DotnetHelper_VerifyCompareManagerHelper"></a> Class VerifyCompareManagerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiVerifyCompareManager](CAMAPI.ApplicationMainForm.ICamApiVerifyCompareManager.md)

```csharp
public static class VerifyCompareManagerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[VerifyCompareManagerHelper](CAMAPI.DotnetHelper.VerifyCompareManagerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_VerifyCompareManagerHelper_GetEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiVerifyCompareManager__"></a> GetEnabled\(ComWrapper<ICamApiVerifyCompareManager\>\)

Whether the "Verify compare" mode is currently enabled

```csharp
public static bool GetEnabled(this ComWrapper<ICamApiVerifyCompareManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVerifyCompareManager](CAMAPI.ApplicationMainForm.ICamApiVerifyCompareManager.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_VerifyCompareManagerHelper_GetMeasureEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiVerifyCompareManager__"></a> GetMeasureEnabled\(ComWrapper<ICamApiVerifyCompareManager\>\)

Whether measuring of the local deviation at the clicked point is enabled

```csharp
public static bool GetMeasureEnabled(this ComWrapper<ICamApiVerifyCompareManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVerifyCompareManager](CAMAPI.ApplicationMainForm.ICamApiVerifyCompareManager.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_VerifyCompareManagerHelper_GetScale_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiVerifyCompareManager__"></a> GetScale\(ComWrapper<ICamApiVerifyCompareManager\>\)

Get the deviation scale (stock reference + positive/negative bands)

```csharp
public static TCamApiVerifyCompareCompareScale GetScale(this ComWrapper<ICamApiVerifyCompareManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVerifyCompareManager](CAMAPI.ApplicationMainForm.ICamApiVerifyCompareManager.md)\>

#### Returns

 [TCamApiVerifyCompareCompareScale](CAMAPI.ApplicationMainForm.TCamApiVerifyCompareCompareScale.md)

### <a id="CAMAPI_DotnetHelper_VerifyCompareManagerHelper_GetTolerance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiVerifyCompareManager__"></a> GetTolerance\(ComWrapper<ICamApiVerifyCompareManager\>\)

Half-width of the green "in tolerance" band, in internal model units (mm)

```csharp
public static double GetTolerance(this ComWrapper<ICamApiVerifyCompareManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVerifyCompareManager](CAMAPI.ApplicationMainForm.ICamApiVerifyCompareManager.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_VerifyCompareManagerHelper_SetEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiVerifyCompareManager__System_Boolean_"></a> SetEnabled\(ComWrapper<ICamApiVerifyCompareManager\>, bool\)

Enable or disable the "Verify compare" mode

```csharp
public static void SetEnabled(this ComWrapper<ICamApiVerifyCompareManager> managerCom, bool value)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVerifyCompareManager](CAMAPI.ApplicationMainForm.ICamApiVerifyCompareManager.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_VerifyCompareManagerHelper_SetMeasureEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiVerifyCompareManager__System_Boolean_"></a> SetMeasureEnabled\(ComWrapper<ICamApiVerifyCompareManager\>, bool\)

Enable or disable measuring of the local deviation at the clicked point

```csharp
public static void SetMeasureEnabled(this ComWrapper<ICamApiVerifyCompareManager> managerCom, bool value)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVerifyCompareManager](CAMAPI.ApplicationMainForm.ICamApiVerifyCompareManager.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_VerifyCompareManagerHelper_SetScale_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiVerifyCompareManager__CAMAPI_ApplicationMainForm_TCamApiVerifyCompareCompareScale_"></a> SetScale\(ComWrapper<ICamApiVerifyCompareManager\>, TCamApiVerifyCompareCompareScale\)

Set the deviation scale (stock reference + positive/negative bands)

```csharp
public static void SetScale(this ComWrapper<ICamApiVerifyCompareManager> managerCom, TCamApiVerifyCompareCompareScale scale)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVerifyCompareManager](CAMAPI.ApplicationMainForm.ICamApiVerifyCompareManager.md)\>

`scale` [TCamApiVerifyCompareCompareScale](CAMAPI.ApplicationMainForm.TCamApiVerifyCompareCompareScale.md)

### <a id="CAMAPI_DotnetHelper_VerifyCompareManagerHelper_SetTolerance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiVerifyCompareManager__System_Double_"></a> SetTolerance\(ComWrapper<ICamApiVerifyCompareManager\>, double\)

Set the "in tolerance" band half-width, in internal model units (mm)

```csharp
public static void SetTolerance(this ComWrapper<ICamApiVerifyCompareManager> managerCom, double value)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVerifyCompareManager](CAMAPI.ApplicationMainForm.ICamApiVerifyCompareManager.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

