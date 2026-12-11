# <a id="CAMIPC_DotnetHelper_PmiToleranceFrameHelper"></a> Class PmiToleranceFrameHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcPmiToleranceFrame](CAMIPC.Pmi.ICamIpcPmiToleranceFrame.md)

```csharp
public static class PmiToleranceFrameHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PmiToleranceFrameHelper](CAMIPC.DotnetHelper.PmiToleranceFrameHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_PmiToleranceFrameHelper_AsPmiToleranceFrame_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmi__"></a> AsPmiToleranceFrame\(ComWrapper<ICamIpcPmi\>\)

Geometric tolerance frame (pkToleranceFrame); null wrapper when the annotation is of another kind or its source gives no values

```csharp
public static ComWrapper<ICamIpcPmiToleranceFrame> AsPmiToleranceFrame(this ComWrapper<ICamIpcPmi> pmiCom)
```

#### Parameters

`pmiCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmi](CAMIPC.Pmi.ICamIpcPmi.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiToleranceFrame](CAMIPC.Pmi.ICamIpcPmiToleranceFrame.md)\>

### <a id="CAMIPC_DotnetHelper_PmiToleranceFrameHelper_Characteristic_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiToleranceFrame__"></a> Characteristic\(ComWrapper<ICamIpcPmiToleranceFrame\>\)

As ICamApiPmiToleranceFrame.Characteristic

```csharp
public static TCamApiPmiToleranceCharacteristic Characteristic(this ComWrapper<ICamIpcPmiToleranceFrame> frameCom)
```

#### Parameters

`frameCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiToleranceFrame](CAMIPC.Pmi.ICamIpcPmiToleranceFrame.md)\>

#### Returns

 [TCamApiPmiToleranceCharacteristic](CAMAPI.Pmi.TCamApiPmiToleranceCharacteristic.md)

### <a id="CAMIPC_DotnetHelper_PmiToleranceFrameHelper_IsDiameterZone_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiToleranceFrame__"></a> IsDiameterZone\(ComWrapper<ICamIpcPmiToleranceFrame\>\)

As ICamApiPmiToleranceFrame.IsDiameterZone

```csharp
public static bool IsDiameterZone(this ComWrapper<ICamIpcPmiToleranceFrame> frameCom)
```

#### Parameters

`frameCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiToleranceFrame](CAMIPC.Pmi.ICamIpcPmiToleranceFrame.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PmiToleranceFrameHelper_MaterialCondition_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiToleranceFrame__"></a> MaterialCondition\(ComWrapper<ICamIpcPmiToleranceFrame\>\)

As ICamApiPmiToleranceFrame.MaterialCondition

```csharp
public static TCamApiPmiMaterialCondition MaterialCondition(this ComWrapper<ICamIpcPmiToleranceFrame> frameCom)
```

#### Parameters

`frameCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiToleranceFrame](CAMIPC.Pmi.ICamIpcPmiToleranceFrame.md)\>

#### Returns

 [TCamApiPmiMaterialCondition](CAMAPI.Pmi.TCamApiPmiMaterialCondition.md)

### <a id="CAMIPC_DotnetHelper_PmiToleranceFrameHelper_PrimaryDatum_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiToleranceFrame__"></a> PrimaryDatum\(ComWrapper<ICamIpcPmiToleranceFrame\>\)

As ICamApiPmiToleranceFrame.PrimaryDatum

```csharp
public static string PrimaryDatum(this ComWrapper<ICamIpcPmiToleranceFrame> frameCom)
```

#### Parameters

`frameCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiToleranceFrame](CAMIPC.Pmi.ICamIpcPmiToleranceFrame.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PmiToleranceFrameHelper_SecondaryDatum_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiToleranceFrame__"></a> SecondaryDatum\(ComWrapper<ICamIpcPmiToleranceFrame\>\)

As ICamApiPmiToleranceFrame.SecondaryDatum

```csharp
public static string SecondaryDatum(this ComWrapper<ICamIpcPmiToleranceFrame> frameCom)
```

#### Parameters

`frameCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiToleranceFrame](CAMIPC.Pmi.ICamIpcPmiToleranceFrame.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PmiToleranceFrameHelper_TertiaryDatum_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiToleranceFrame__"></a> TertiaryDatum\(ComWrapper<ICamIpcPmiToleranceFrame\>\)

As ICamApiPmiToleranceFrame.TertiaryDatum

```csharp
public static string TertiaryDatum(this ComWrapper<ICamIpcPmiToleranceFrame> frameCom)
```

#### Parameters

`frameCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiToleranceFrame](CAMIPC.Pmi.ICamIpcPmiToleranceFrame.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PmiToleranceFrameHelper_Tolerance_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiToleranceFrame__"></a> Tolerance\(ComWrapper<ICamIpcPmiToleranceFrame\>\)

As ICamApiPmiToleranceFrame.Tolerance

```csharp
public static string Tolerance(this ComWrapper<ICamIpcPmiToleranceFrame> frameCom)
```

#### Parameters

`frameCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiToleranceFrame](CAMIPC.Pmi.ICamIpcPmiToleranceFrame.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PmiToleranceFrameHelper_ToleranceValue_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiToleranceFrame__"></a> ToleranceValue\(ComWrapper<ICamIpcPmiToleranceFrame\>\)

As ICamApiPmiToleranceFrame.ToleranceValue

```csharp
public static double ToleranceValue(this ComWrapper<ICamIpcPmiToleranceFrame> frameCom)
```

#### Parameters

`frameCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiToleranceFrame](CAMIPC.Pmi.ICamIpcPmiToleranceFrame.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PmiToleranceFrameHelper_ToleranceValueInProjectUnits_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiToleranceFrame__"></a> ToleranceValueInProjectUnits\(ComWrapper<ICamIpcPmiToleranceFrame\>\)

As ICamApiPmiToleranceFrame.ToleranceValueInProjectUnits

```csharp
public static double ToleranceValueInProjectUnits(this ComWrapper<ICamIpcPmiToleranceFrame> frameCom)
```

#### Parameters

`frameCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiToleranceFrame](CAMIPC.Pmi.ICamIpcPmiToleranceFrame.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

