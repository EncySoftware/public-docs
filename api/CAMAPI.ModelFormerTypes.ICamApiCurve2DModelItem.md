# <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem"></a> Interface ICamApiCurve2DModelItem

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("160BB2F9-55AA-417D-9543-361EBA3D19A6")]
public interface ICamApiCurve2DModelItem
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem_Compensated"></a> Compensated

```csharp
bool Compensated { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem_Compensation"></a> Compensation

```csharp
bool Compensation { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem_EndLimit"></a> EndLimit

```csharp
TST3DPoint EndLimit { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem_IsInverted"></a> IsInverted

```csharp
bool IsInverted { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem_IsLeft"></a> IsLeft

```csharp
bool IsLeft { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem_IsStartPointFixed"></a> IsStartPointFixed

```csharp
bool IsStartPointFixed { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem_StartLimit"></a> StartLimit

```csharp
TST3DPoint StartLimit { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem_StartPoint"></a> StartPoint

```csharp
TST3DPoint StartPoint { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem_WithReturn"></a> WithReturn

```csharp
bool WithReturn { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem_GetTrimmedCurve_CAMAPI_ResultStatus_TResultStatus__"></a> GetTrimmedCurve\(out TResultStatus\)

```csharp
ICamApiCurve GetTrimmedCurve(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem_GetUntrimmedCurve_CAMAPI_ResultStatus_TResultStatus__"></a> GetUntrimmedCurve\(out TResultStatus\)

```csharp
ICamApiCurve GetUntrimmedCurve(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem_ResetStartPoint_CAMAPI_ResultStatus_TResultStatus__"></a> ResetStartPoint\(out TResultStatus\)

```csharp
void ResetStartPoint(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem_SetEndLimit_STTypes_TST3DPoint_CAMAPI_ResultStatus_TResultStatus__"></a> SetEndLimit\(TST3DPoint, out TResultStatus\)

```csharp
void SetEndLimit(TST3DPoint Point, out TResultStatus ResultStatus)
```

#### Parameters

`Point` [TST3DPoint](STTypes.TST3DPoint.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem_SetStartLimit_STTypes_TST3DPoint_CAMAPI_ResultStatus_TResultStatus__"></a> SetStartLimit\(TST3DPoint, out TResultStatus\)

```csharp
void SetStartLimit(TST3DPoint Point, out TResultStatus ResultStatus)
```

#### Parameters

`Point` [TST3DPoint](STTypes.TST3DPoint.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve2DModelItem_SetStartPoint_STTypes_TST3DPoint_CAMAPI_ResultStatus_TResultStatus__"></a> SetStartPoint\(TST3DPoint, out TResultStatus\)

```csharp
void SetStartPoint(TST3DPoint Point, out TResultStatus ResultStatus)
```

#### Parameters

`Point` [TST3DPoint](STTypes.TST3DPoint.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

