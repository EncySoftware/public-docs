# <a id="CAMIPC_DotnetHelper_VerifyCompareManagerHelper"></a> Class VerifyCompareManagerHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcVerifyCompareManager](CAMIPC.ApplicationMainForm.ICamIpcVerifyCompareManager.md)

```csharp
public static class VerifyCompareManagerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[VerifyCompareManagerHelper](CAMIPC.DotnetHelper.VerifyCompareManagerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_VerifyCompareManagerHelper_GetEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcVerifyCompareManager__"></a> GetEnabled\(ComWrapper<ICamIpcVerifyCompareManager\>\)

Whether the "Verify compare" mode is currently enabled

```csharp
public static bool GetEnabled(this ComWrapper<ICamIpcVerifyCompareManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcVerifyCompareManager](CAMIPC.ApplicationMainForm.ICamIpcVerifyCompareManager.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_VerifyCompareManagerHelper_GetMeasureEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcVerifyCompareManager__"></a> GetMeasureEnabled\(ComWrapper<ICamIpcVerifyCompareManager\>\)

Whether measuring of the local deviation at the clicked point is enabled

```csharp
public static bool GetMeasureEnabled(this ComWrapper<ICamIpcVerifyCompareManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcVerifyCompareManager](CAMIPC.ApplicationMainForm.ICamIpcVerifyCompareManager.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_VerifyCompareManagerHelper_GetScale_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcVerifyCompareManager__"></a> GetScale\(ComWrapper<ICamIpcVerifyCompareManager\>\)

Get the deviation scale (stock reference + positive/negative bands)

```csharp
public static TCamApiVerifyCompareCompareScale GetScale(this ComWrapper<ICamIpcVerifyCompareManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcVerifyCompareManager](CAMIPC.ApplicationMainForm.ICamIpcVerifyCompareManager.md)\>

#### Returns

 [TCamApiVerifyCompareCompareScale](CAMAPI.ApplicationMainForm.TCamApiVerifyCompareCompareScale.md)

### <a id="CAMIPC_DotnetHelper_VerifyCompareManagerHelper_GetTolerance_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcVerifyCompareManager__"></a> GetTolerance\(ComWrapper<ICamIpcVerifyCompareManager\>\)

Half-width of the green "in tolerance" band, in internal model units (mm)

```csharp
public static double GetTolerance(this ComWrapper<ICamIpcVerifyCompareManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcVerifyCompareManager](CAMIPC.ApplicationMainForm.ICamIpcVerifyCompareManager.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_VerifyCompareManagerHelper_SetEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcVerifyCompareManager__System_Boolean_"></a> SetEnabled\(ComWrapper<ICamIpcVerifyCompareManager\>, bool\)

Enable or disable the "Verify compare" mode

```csharp
public static void SetEnabled(this ComWrapper<ICamIpcVerifyCompareManager> managerCom, bool value)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcVerifyCompareManager](CAMIPC.ApplicationMainForm.ICamIpcVerifyCompareManager.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_VerifyCompareManagerHelper_SetMeasureEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcVerifyCompareManager__System_Boolean_"></a> SetMeasureEnabled\(ComWrapper<ICamIpcVerifyCompareManager\>, bool\)

Enable or disable measuring of the local deviation at the clicked point

```csharp
public static void SetMeasureEnabled(this ComWrapper<ICamIpcVerifyCompareManager> managerCom, bool value)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcVerifyCompareManager](CAMIPC.ApplicationMainForm.ICamIpcVerifyCompareManager.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_VerifyCompareManagerHelper_SetScale_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcVerifyCompareManager__CAMAPI_ApplicationMainForm_TCamApiVerifyCompareCompareScale_"></a> SetScale\(ComWrapper<ICamIpcVerifyCompareManager\>, TCamApiVerifyCompareCompareScale\)

Set the deviation scale (stock reference + positive/negative bands)

```csharp
public static void SetScale(this ComWrapper<ICamIpcVerifyCompareManager> managerCom, TCamApiVerifyCompareCompareScale scale)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcVerifyCompareManager](CAMIPC.ApplicationMainForm.ICamIpcVerifyCompareManager.md)\>

`scale` [TCamApiVerifyCompareCompareScale](CAMAPI.ApplicationMainForm.TCamApiVerifyCompareCompareScale.md)

### <a id="CAMIPC_DotnetHelper_VerifyCompareManagerHelper_SetTolerance_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcVerifyCompareManager__System_Double_"></a> SetTolerance\(ComWrapper<ICamIpcVerifyCompareManager\>, double\)

Set the "in tolerance" band half-width, in internal model units (mm)

```csharp
public static void SetTolerance(this ComWrapper<ICamIpcVerifyCompareManager> managerCom, double value)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcVerifyCompareManager](CAMIPC.ApplicationMainForm.ICamIpcVerifyCompareManager.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

