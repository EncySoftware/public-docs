# <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon"></a> Interface ICamApiLatheCycleCommon

Namespace: [CAMAPI.ModelFormerLatheTypes](CAMAPI.ModelFormerLatheTypes.md)  
Assembly: CAMAPI.ModelFormerLatheTypes.dll  

```csharp
[Guid("F38F1607-D38B-4045-8E6F-FE70AE99A480")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiLatheCycleCommon
```

## Properties

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon_FinishPassStock"></a> FinishPassStock

```csharp
TLatheStockAllowance FinishPassStock { get; set; }
```

#### Property Value

 [TLatheStockAllowance](CAMAPI.ModelFormerLatheTypes.TLatheStockAllowance.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon_InterpolationTolerance"></a> InterpolationTolerance

```csharp
double InterpolationTolerance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon_Inverted"></a> Inverted

```csharp
bool Inverted { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon_MachineUnderAxis"></a> MachineUnderAxis

```csharp
bool MachineUnderAxis { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon_MachiningSide"></a> MachiningSide

```csharp
TLatheMachiningSide MachiningSide { get; set; }
```

#### Property Value

 [TLatheMachiningSide](CAMAPI.ModelFormerLatheTypes.TLatheMachiningSide.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon_RoundingRadius"></a> RoundingRadius

```csharp
double RoundingRadius { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon_GetIsToolAnglesAbsolute_CAMAPI_ModelFormerLatheTypes_TLatheToolAnglesAbsolute__CAMAPI_ResultStatus_TResultStatus__"></a> GetIsToolAnglesAbsolute\(out TLatheToolAnglesAbsolute, out TResultStatus\)

```csharp
bool GetIsToolAnglesAbsolute(out TLatheToolAnglesAbsolute Data, out TResultStatus ResultStatus)
```

#### Parameters

`Data` [TLatheToolAnglesAbsolute](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesAbsolute.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon_GetIsToolAnglesAll_CAMAPI_ModelFormerLatheTypes_TLatheToolAnglesAll__CAMAPI_ResultStatus_TResultStatus__"></a> GetIsToolAnglesAll\(out TLatheToolAnglesAll, out TResultStatus\)

```csharp
bool GetIsToolAnglesAll(out TLatheToolAnglesAll Data, out TResultStatus ResultStatus)
```

#### Parameters

`Data` [TLatheToolAnglesAll](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesAll.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon_GetIsToolAnglesFlat_CAMAPI_ModelFormerLatheTypes_TLatheToolAnglesFlat__CAMAPI_ResultStatus_TResultStatus__"></a> GetIsToolAnglesFlat\(out TLatheToolAnglesFlat, out TResultStatus\)

```csharp
bool GetIsToolAnglesFlat(out TLatheToolAnglesFlat Data, out TResultStatus ResultStatus)
```

#### Parameters

`Data` [TLatheToolAnglesFlat](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesFlat.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon_GetIsToolAnglesGroove_CAMAPI_ModelFormerLatheTypes_TLatheToolAnglesGroove__CAMAPI_ResultStatus_TResultStatus__"></a> GetIsToolAnglesGroove\(out TLatheToolAnglesGroove, out TResultStatus\)

```csharp
bool GetIsToolAnglesGroove(out TLatheToolAnglesGroove Data, out TResultStatus ResultStatus)
```

#### Parameters

`Data` [TLatheToolAnglesGroove](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesGroove.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon_GetIsToolAnglesOff_CAMAPI_ModelFormerLatheTypes_TLatheToolAnglesOff__CAMAPI_ResultStatus_TResultStatus__"></a> GetIsToolAnglesOff\(out TLatheToolAnglesOff, out TResultStatus\)

```csharp
bool GetIsToolAnglesOff(out TLatheToolAnglesOff Data, out TResultStatus ResultStatus)
```

#### Parameters

`Data` [TLatheToolAnglesOff](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesOff.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon_GetIsToolAnglesSteeply_CAMAPI_ModelFormerLatheTypes_TLatheToolAnglesSteeply__CAMAPI_ResultStatus_TResultStatus__"></a> GetIsToolAnglesSteeply\(out TLatheToolAnglesSteeply, out TResultStatus\)

```csharp
bool GetIsToolAnglesSteeply(out TLatheToolAnglesSteeply Data, out TResultStatus ResultStatus)
```

#### Parameters

`Data` [TLatheToolAnglesSteeply](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesSteeply.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon_GetIsToolAnglesWithoutPlunge_CAMAPI_ModelFormerLatheTypes_TLatheToolAnglesWithoutPlunge__CAMAPI_ResultStatus_TResultStatus__"></a> GetIsToolAnglesWithoutPlunge\(out TLatheToolAnglesWithoutPlunge, out TResultStatus\)

```csharp
bool GetIsToolAnglesWithoutPlunge(out TLatheToolAnglesWithoutPlunge Data, out TResultStatus ResultStatus)
```

#### Parameters

`Data` [TLatheToolAnglesWithoutPlunge](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesWithoutPlunge.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon_SetToolAnglesAbsolute_CAMAPI_ModelFormerLatheTypes_TLatheToolAnglesAbsolute_CAMAPI_ResultStatus_TResultStatus__"></a> SetToolAnglesAbsolute\(TLatheToolAnglesAbsolute, out TResultStatus\)

```csharp
void SetToolAnglesAbsolute(TLatheToolAnglesAbsolute Data, out TResultStatus ResultStatus)
```

#### Parameters

`Data` [TLatheToolAnglesAbsolute](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesAbsolute.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon_SetToolAnglesAll_CAMAPI_ModelFormerLatheTypes_TLatheToolAnglesAll_CAMAPI_ResultStatus_TResultStatus__"></a> SetToolAnglesAll\(TLatheToolAnglesAll, out TResultStatus\)

```csharp
void SetToolAnglesAll(TLatheToolAnglesAll Data, out TResultStatus ResultStatus)
```

#### Parameters

`Data` [TLatheToolAnglesAll](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesAll.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon_SetToolAnglesFlat_CAMAPI_ModelFormerLatheTypes_TLatheToolAnglesFlat_CAMAPI_ResultStatus_TResultStatus__"></a> SetToolAnglesFlat\(TLatheToolAnglesFlat, out TResultStatus\)

```csharp
void SetToolAnglesFlat(TLatheToolAnglesFlat Data, out TResultStatus ResultStatus)
```

#### Parameters

`Data` [TLatheToolAnglesFlat](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesFlat.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon_SetToolAnglesGroove_CAMAPI_ModelFormerLatheTypes_TLatheToolAnglesGroove_CAMAPI_ResultStatus_TResultStatus__"></a> SetToolAnglesGroove\(TLatheToolAnglesGroove, out TResultStatus\)

```csharp
void SetToolAnglesGroove(TLatheToolAnglesGroove Data, out TResultStatus ResultStatus)
```

#### Parameters

`Data` [TLatheToolAnglesGroove](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesGroove.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon_SetToolAnglesOff_CAMAPI_ModelFormerLatheTypes_TLatheToolAnglesOff_CAMAPI_ResultStatus_TResultStatus__"></a> SetToolAnglesOff\(TLatheToolAnglesOff, out TResultStatus\)

```csharp
void SetToolAnglesOff(TLatheToolAnglesOff Data, out TResultStatus ResultStatus)
```

#### Parameters

`Data` [TLatheToolAnglesOff](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesOff.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon_SetToolAnglesSteeply_CAMAPI_ModelFormerLatheTypes_TLatheToolAnglesSteeply_CAMAPI_ResultStatus_TResultStatus__"></a> SetToolAnglesSteeply\(TLatheToolAnglesSteeply, out TResultStatus\)

```csharp
void SetToolAnglesSteeply(TLatheToolAnglesSteeply Data, out TResultStatus ResultStatus)
```

#### Parameters

`Data` [TLatheToolAnglesSteeply](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesSteeply.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleCommon_SetToolAnglesWithoutPlunge_CAMAPI_ModelFormerLatheTypes_TLatheToolAnglesWithoutPlunge_CAMAPI_ResultStatus_TResultStatus__"></a> SetToolAnglesWithoutPlunge\(TLatheToolAnglesWithoutPlunge, out TResultStatus\)

```csharp
void SetToolAnglesWithoutPlunge(TLatheToolAnglesWithoutPlunge Data, out TResultStatus ResultStatus)
```

#### Parameters

`Data` [TLatheToolAnglesWithoutPlunge](CAMAPI.ModelFormerLatheTypes.TLatheToolAnglesWithoutPlunge.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

