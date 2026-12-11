# <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleChipBreakingDwell"></a> Interface ICamApiLatheCycleChipBreakingDwell

Namespace: [CAMAPI.ModelFormerLatheTypes](CAMAPI.ModelFormerLatheTypes.md)  
Assembly: CAMAPI.ModelFormerLatheTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("4C9B660C-A26E-4A8A-8620-107273A8B7B2")]
public interface ICamApiLatheCycleChipBreakingDwell
```

## Properties

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleChipBreakingDwell_DwellMode"></a> DwellMode

```csharp
TLatheChipBreakingDwellMode DwellMode { get; set; }
```

#### Property Value

 [TLatheChipBreakingDwellMode](CAMAPI.ModelFormerLatheTypes.TLatheChipBreakingDwellMode.md)

## Methods

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleChipBreakingDwell_GetDwellIsOff_CAMAPI_ResultStatus_TResultStatus__"></a> GetDwellIsOff\(out TResultStatus\)

```csharp
bool GetDwellIsOff(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleChipBreakingDwell_GetDwellIsRevolution_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetDwellIsRevolution\(out double, out TResultStatus\)

```csharp
bool GetDwellIsRevolution(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleChipBreakingDwell_GetDwellIsSecond_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetDwellIsSecond\(out double, out TResultStatus\)

```csharp
bool GetDwellIsSecond(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleChipBreakingDwell_SetDwellIsOff_CAMAPI_ResultStatus_TResultStatus__"></a> SetDwellIsOff\(out TResultStatus\)

```csharp
void SetDwellIsOff(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleChipBreakingDwell_SetDwellIsRevolution_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetDwellIsRevolution\(double, out TResultStatus\)

```csharp
void SetDwellIsRevolution(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleChipBreakingDwell_SetDwellIsSecond_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetDwellIsSecond\(double, out TResultStatus\)

```csharp
void SetDwellIsSecond(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

