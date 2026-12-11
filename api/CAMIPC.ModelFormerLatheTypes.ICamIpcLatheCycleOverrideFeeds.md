# <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds"></a> Interface ICamIpcLatheCycleOverrideFeeds

Namespace: [CAMIPC.ModelFormerLatheTypes](CAMIPC.ModelFormerLatheTypes.md)  
Assembly: CAMIPC.ModelFormerLatheTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("D846F59D-A461-42F9-80E5-5FDAA9263B55")]
public interface ICamIpcLatheCycleOverrideFeeds
```

## Properties

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_CutFeedMeasurement"></a> CutFeedMeasurement

```csharp
TLatheFeedRelativeMeasurement CutFeedMeasurement { get; set; }
```

#### Property Value

 [TLatheFeedRelativeMeasurement](CAMAPI.ModelFormerLatheTypes.TLatheFeedRelativeMeasurement.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_EngageFeedMeasurement"></a> EngageFeedMeasurement

```csharp
TLatheFeedRelativeMeasurement EngageFeedMeasurement { get; set; }
```

#### Property Value

 [TLatheFeedRelativeMeasurement](CAMAPI.ModelFormerLatheTypes.TLatheFeedRelativeMeasurement.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_FinishCutFeedMeasurement"></a> FinishCutFeedMeasurement

```csharp
TLatheFeedRelativeMeasurement FinishCutFeedMeasurement { get; set; }
```

#### Property Value

 [TLatheFeedRelativeMeasurement](CAMAPI.ModelFormerLatheTypes.TLatheFeedRelativeMeasurement.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_IsOverride"></a> IsOverride

```csharp
bool IsOverride { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_RetractFeedMeasurement"></a> RetractFeedMeasurement

```csharp
TLatheFeedRelativeMeasurement RetractFeedMeasurement { get; set; }
```

#### Property Value

 [TLatheFeedRelativeMeasurement](CAMAPI.ModelFormerLatheTypes.TLatheFeedRelativeMeasurement.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_TraversalFeedMeasurement"></a> TraversalFeedMeasurement

```csharp
TLatheFeedRelativeMeasurement TraversalFeedMeasurement { get; set; }
```

#### Property Value

 [TLatheFeedRelativeMeasurement](CAMAPI.ModelFormerLatheTypes.TLatheFeedRelativeMeasurement.md)

## Methods

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_GetCutFeedIsPerMinute_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCutFeedIsPerMinute\(out double, ref TExecuteContext\)

```csharp
bool GetCutFeedIsPerMinute(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_GetCutFeedIsPerRevolution_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCutFeedIsPerRevolution\(out double, ref TExecuteContext\)

```csharp
bool GetCutFeedIsPerRevolution(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_GetCutFeedIsPercent_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCutFeedIsPercent\(out double, ref TExecuteContext\)

```csharp
bool GetCutFeedIsPercent(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_GetEngageFeedIsPerMinute_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetEngageFeedIsPerMinute\(out double, ref TExecuteContext\)

```csharp
bool GetEngageFeedIsPerMinute(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_GetEngageFeedIsPerRevolution_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetEngageFeedIsPerRevolution\(out double, ref TExecuteContext\)

```csharp
bool GetEngageFeedIsPerRevolution(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_GetEngageFeedIsPercent_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetEngageFeedIsPercent\(out double, ref TExecuteContext\)

```csharp
bool GetEngageFeedIsPercent(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_GetFinishCutFeedIsPerMinute_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFinishCutFeedIsPerMinute\(out double, ref TExecuteContext\)

```csharp
bool GetFinishCutFeedIsPerMinute(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_GetFinishCutFeedIsPerRevolution_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFinishCutFeedIsPerRevolution\(out double, ref TExecuteContext\)

```csharp
bool GetFinishCutFeedIsPerRevolution(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_GetFinishCutFeedIsPercent_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFinishCutFeedIsPercent\(out double, ref TExecuteContext\)

```csharp
bool GetFinishCutFeedIsPercent(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_GetRetractFeedIsPerMinute_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetRetractFeedIsPerMinute\(out double, ref TExecuteContext\)

```csharp
bool GetRetractFeedIsPerMinute(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_GetRetractFeedIsPerRevolution_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetRetractFeedIsPerRevolution\(out double, ref TExecuteContext\)

```csharp
bool GetRetractFeedIsPerRevolution(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_GetRetractFeedIsPercent_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetRetractFeedIsPercent\(out double, ref TExecuteContext\)

```csharp
bool GetRetractFeedIsPercent(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_GetTraversalFeedIsPerMinute_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetTraversalFeedIsPerMinute\(out double, ref TExecuteContext\)

```csharp
bool GetTraversalFeedIsPerMinute(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_GetTraversalFeedIsPerRevolution_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetTraversalFeedIsPerRevolution\(out double, ref TExecuteContext\)

```csharp
bool GetTraversalFeedIsPerRevolution(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_GetTraversalFeedIsPercent_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetTraversalFeedIsPercent\(out double, ref TExecuteContext\)

```csharp
bool GetTraversalFeedIsPercent(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_GetTraversalFeedIsRapid_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetTraversalFeedIsRapid\(ref TExecuteContext\)

```csharp
bool GetTraversalFeedIsRapid(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_SetCutFeedIsPerMinute_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetCutFeedIsPerMinute\(double, ref TExecuteContext\)

```csharp
void SetCutFeedIsPerMinute(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_SetCutFeedIsPerRevolution_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetCutFeedIsPerRevolution\(double, ref TExecuteContext\)

```csharp
void SetCutFeedIsPerRevolution(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_SetCutFeedIsPercent_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetCutFeedIsPercent\(double, ref TExecuteContext\)

```csharp
void SetCutFeedIsPercent(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_SetEngageFeedIsPerMinute_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetEngageFeedIsPerMinute\(double, ref TExecuteContext\)

```csharp
void SetEngageFeedIsPerMinute(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_SetEngageFeedIsPerRevolution_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetEngageFeedIsPerRevolution\(double, ref TExecuteContext\)

```csharp
void SetEngageFeedIsPerRevolution(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_SetEngageFeedIsPercent_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetEngageFeedIsPercent\(double, ref TExecuteContext\)

```csharp
void SetEngageFeedIsPercent(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_SetFinishCutFeedIsPerMinute_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetFinishCutFeedIsPerMinute\(double, ref TExecuteContext\)

```csharp
void SetFinishCutFeedIsPerMinute(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_SetFinishCutFeedIsPerRevolution_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetFinishCutFeedIsPerRevolution\(double, ref TExecuteContext\)

```csharp
void SetFinishCutFeedIsPerRevolution(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_SetFinishCutFeedIsPercent_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetFinishCutFeedIsPercent\(double, ref TExecuteContext\)

```csharp
void SetFinishCutFeedIsPercent(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_SetRetractFeedIsPerMinute_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetRetractFeedIsPerMinute\(double, ref TExecuteContext\)

```csharp
void SetRetractFeedIsPerMinute(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_SetRetractFeedIsPerRevolution_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetRetractFeedIsPerRevolution\(double, ref TExecuteContext\)

```csharp
void SetRetractFeedIsPerRevolution(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_SetRetractFeedIsPercent_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetRetractFeedIsPercent\(double, ref TExecuteContext\)

```csharp
void SetRetractFeedIsPercent(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_SetTraversalFeedIsPerMinute_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetTraversalFeedIsPerMinute\(double, ref TExecuteContext\)

```csharp
void SetTraversalFeedIsPerMinute(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_SetTraversalFeedIsPerRevolution_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetTraversalFeedIsPerRevolution\(double, ref TExecuteContext\)

```csharp
void SetTraversalFeedIsPerRevolution(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_SetTraversalFeedIsPercent_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetTraversalFeedIsPercent\(double, ref TExecuteContext\)

```csharp
void SetTraversalFeedIsPercent(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOverrideFeeds_SetTraversalFeedIsRapid_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetTraversalFeedIsRapid\(ref TExecuteContext\)

```csharp
void SetTraversalFeedIsRapid(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

