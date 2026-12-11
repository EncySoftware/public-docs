# <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGrooveBackOff"></a> Interface ICamApiLatheCycleGrooveBackOff

Namespace: [CAMAPI.ModelFormerLatheTypes](CAMAPI.ModelFormerLatheTypes.md)  
Assembly: CAMAPI.ModelFormerLatheTypes.dll  

```csharp
[Guid("7E3D8B21-4F76-4D9C-A153-D4F9C2B8A6E0")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiLatheCycleGrooveBackOff
```

## Properties

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGrooveBackOff_BackOffType"></a> BackOffType

```csharp
TLatheGrooveBackOffType BackOffType { get; set; }
```

#### Property Value

 [TLatheGrooveBackOffType](CAMAPI.ModelFormerLatheTypes.TLatheGrooveBackOffType.md)

## Methods

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGrooveBackOff_GetBackOffIsDistance_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetBackOffIsDistance\(out double, out TResultStatus\)

```csharp
bool GetBackOffIsDistance(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGrooveBackOff_GetBackOffIsPercent_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetBackOffIsPercent\(out double, out TResultStatus\)

```csharp
bool GetBackOffIsPercent(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGrooveBackOff_SetBackOffIsDistance_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetBackOffIsDistance\(double, out TResultStatus\)

```csharp
void SetBackOffIsDistance(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGrooveBackOff_SetBackOffIsPercent_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetBackOffIsPercent\(double, out TResultStatus\)

```csharp
void SetBackOffIsPercent(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

