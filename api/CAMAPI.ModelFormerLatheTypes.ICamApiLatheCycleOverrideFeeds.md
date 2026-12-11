# <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds"></a> Interface ICamApiLatheCycleOverrideFeeds

Namespace: [CAMAPI.ModelFormerLatheTypes](CAMAPI.ModelFormerLatheTypes.md)  
Assembly: CAMAPI.ModelFormerLatheTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("D8A8D018-83A2-49E8-8A59-9BD91B12398B")]
public interface ICamApiLatheCycleOverrideFeeds
```

## Properties

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_CutFeedMeasurement"></a> CutFeedMeasurement

```csharp
TLatheFeedRelativeMeasurement CutFeedMeasurement { get; set; }
```

#### Property Value

 [TLatheFeedRelativeMeasurement](CAMAPI.ModelFormerLatheTypes.TLatheFeedRelativeMeasurement.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_EngageFeedMeasurement"></a> EngageFeedMeasurement

```csharp
TLatheFeedRelativeMeasurement EngageFeedMeasurement { get; set; }
```

#### Property Value

 [TLatheFeedRelativeMeasurement](CAMAPI.ModelFormerLatheTypes.TLatheFeedRelativeMeasurement.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_FinishCutFeedMeasurement"></a> FinishCutFeedMeasurement

```csharp
TLatheFeedRelativeMeasurement FinishCutFeedMeasurement { get; set; }
```

#### Property Value

 [TLatheFeedRelativeMeasurement](CAMAPI.ModelFormerLatheTypes.TLatheFeedRelativeMeasurement.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_IsOverride"></a> IsOverride

```csharp
bool IsOverride { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_RetractFeedMeasurement"></a> RetractFeedMeasurement

```csharp
TLatheFeedRelativeMeasurement RetractFeedMeasurement { get; set; }
```

#### Property Value

 [TLatheFeedRelativeMeasurement](CAMAPI.ModelFormerLatheTypes.TLatheFeedRelativeMeasurement.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_TraversalFeedMeasurement"></a> TraversalFeedMeasurement

```csharp
TLatheFeedRelativeMeasurement TraversalFeedMeasurement { get; set; }
```

#### Property Value

 [TLatheFeedRelativeMeasurement](CAMAPI.ModelFormerLatheTypes.TLatheFeedRelativeMeasurement.md)

## Methods

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_GetCutFeedIsPerMinute_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetCutFeedIsPerMinute\(out double, out TResultStatus\)

```csharp
bool GetCutFeedIsPerMinute(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_GetCutFeedIsPerRevolution_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetCutFeedIsPerRevolution\(out double, out TResultStatus\)

```csharp
bool GetCutFeedIsPerRevolution(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_GetCutFeedIsPercent_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetCutFeedIsPercent\(out double, out TResultStatus\)

```csharp
bool GetCutFeedIsPercent(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_GetEngageFeedIsPerMinute_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetEngageFeedIsPerMinute\(out double, out TResultStatus\)

```csharp
bool GetEngageFeedIsPerMinute(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_GetEngageFeedIsPerRevolution_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetEngageFeedIsPerRevolution\(out double, out TResultStatus\)

```csharp
bool GetEngageFeedIsPerRevolution(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_GetEngageFeedIsPercent_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetEngageFeedIsPercent\(out double, out TResultStatus\)

```csharp
bool GetEngageFeedIsPercent(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_GetFinishCutFeedIsPerMinute_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetFinishCutFeedIsPerMinute\(out double, out TResultStatus\)

```csharp
bool GetFinishCutFeedIsPerMinute(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_GetFinishCutFeedIsPerRevolution_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetFinishCutFeedIsPerRevolution\(out double, out TResultStatus\)

```csharp
bool GetFinishCutFeedIsPerRevolution(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_GetFinishCutFeedIsPercent_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetFinishCutFeedIsPercent\(out double, out TResultStatus\)

```csharp
bool GetFinishCutFeedIsPercent(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_GetRetractFeedIsPerMinute_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetRetractFeedIsPerMinute\(out double, out TResultStatus\)

```csharp
bool GetRetractFeedIsPerMinute(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_GetRetractFeedIsPerRevolution_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetRetractFeedIsPerRevolution\(out double, out TResultStatus\)

```csharp
bool GetRetractFeedIsPerRevolution(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_GetRetractFeedIsPercent_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetRetractFeedIsPercent\(out double, out TResultStatus\)

```csharp
bool GetRetractFeedIsPercent(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_GetTraversalFeedIsPerMinute_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetTraversalFeedIsPerMinute\(out double, out TResultStatus\)

```csharp
bool GetTraversalFeedIsPerMinute(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_GetTraversalFeedIsPerRevolution_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetTraversalFeedIsPerRevolution\(out double, out TResultStatus\)

```csharp
bool GetTraversalFeedIsPerRevolution(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_GetTraversalFeedIsPercent_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetTraversalFeedIsPercent\(out double, out TResultStatus\)

```csharp
bool GetTraversalFeedIsPercent(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_GetTraversalFeedIsRapid_CAMAPI_ResultStatus_TResultStatus__"></a> GetTraversalFeedIsRapid\(out TResultStatus\)

```csharp
bool GetTraversalFeedIsRapid(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_SetCutFeedIsPerMinute_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetCutFeedIsPerMinute\(double, out TResultStatus\)

```csharp
void SetCutFeedIsPerMinute(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_SetCutFeedIsPerRevolution_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetCutFeedIsPerRevolution\(double, out TResultStatus\)

```csharp
void SetCutFeedIsPerRevolution(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_SetCutFeedIsPercent_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetCutFeedIsPercent\(double, out TResultStatus\)

```csharp
void SetCutFeedIsPercent(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_SetEngageFeedIsPerMinute_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetEngageFeedIsPerMinute\(double, out TResultStatus\)

```csharp
void SetEngageFeedIsPerMinute(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_SetEngageFeedIsPerRevolution_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetEngageFeedIsPerRevolution\(double, out TResultStatus\)

```csharp
void SetEngageFeedIsPerRevolution(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_SetEngageFeedIsPercent_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetEngageFeedIsPercent\(double, out TResultStatus\)

```csharp
void SetEngageFeedIsPercent(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_SetFinishCutFeedIsPerMinute_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetFinishCutFeedIsPerMinute\(double, out TResultStatus\)

```csharp
void SetFinishCutFeedIsPerMinute(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_SetFinishCutFeedIsPerRevolution_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetFinishCutFeedIsPerRevolution\(double, out TResultStatus\)

```csharp
void SetFinishCutFeedIsPerRevolution(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_SetFinishCutFeedIsPercent_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetFinishCutFeedIsPercent\(double, out TResultStatus\)

```csharp
void SetFinishCutFeedIsPercent(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_SetRetractFeedIsPerMinute_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetRetractFeedIsPerMinute\(double, out TResultStatus\)

```csharp
void SetRetractFeedIsPerMinute(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_SetRetractFeedIsPerRevolution_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetRetractFeedIsPerRevolution\(double, out TResultStatus\)

```csharp
void SetRetractFeedIsPerRevolution(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_SetRetractFeedIsPercent_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetRetractFeedIsPercent\(double, out TResultStatus\)

```csharp
void SetRetractFeedIsPercent(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_SetTraversalFeedIsPerMinute_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetTraversalFeedIsPerMinute\(double, out TResultStatus\)

```csharp
void SetTraversalFeedIsPerMinute(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_SetTraversalFeedIsPerRevolution_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetTraversalFeedIsPerRevolution\(double, out TResultStatus\)

```csharp
void SetTraversalFeedIsPerRevolution(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_SetTraversalFeedIsPercent_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetTraversalFeedIsPercent\(double, out TResultStatus\)

```csharp
void SetTraversalFeedIsPercent(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleOverrideFeeds_SetTraversalFeedIsRapid_CAMAPI_ResultStatus_TResultStatus__"></a> SetTraversalFeedIsRapid\(out TResultStatus\)

```csharp
void SetTraversalFeedIsRapid(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

