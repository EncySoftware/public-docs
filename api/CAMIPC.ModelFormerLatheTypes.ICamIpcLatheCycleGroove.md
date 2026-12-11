# <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove"></a> Interface ICamIpcLatheCycleGroove

Namespace: [CAMIPC.ModelFormerLatheTypes](CAMIPC.ModelFormerLatheTypes.md)  
Assembly: CAMIPC.ModelFormerLatheTypes.dll  

```csharp
[Guid("6738F5DF-DD5A-453B-B374-42D3C362D732")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcLatheCycleGroove
```

## Properties

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_AdjustStepEnabled"></a> AdjustStepEnabled

```csharp
bool AdjustStepEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_AdjustStepType"></a> AdjustStepType

```csharp
TLatheGrooveStepType AdjustStepType { get; set; }
```

#### Property Value

 [TLatheGrooveStepType](CAMAPI.ModelFormerLatheTypes.TLatheGrooveStepType.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_FinishDirection"></a> FinishDirection

```csharp
TLatheGrooveFinishDirection FinishDirection { get; set; }
```

#### Property Value

 [TLatheGrooveFinishDirection](CAMAPI.ModelFormerLatheTypes.TLatheGrooveFinishDirection.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_MaxScallopType"></a> MaxScallopType

```csharp
TLatheGrooveStepType MaxScallopType { get; set; }
```

#### Property Value

 [TLatheGrooveStepType](CAMAPI.ModelFormerLatheTypes.TLatheGrooveStepType.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_Passes"></a> Passes

```csharp
TLatheZigzagPasses Passes { get; set; }
```

#### Property Value

 [TLatheZigzagPasses](CAMAPI.ModelFormerLatheTypes.TLatheZigzagPasses.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_RoughDirection"></a> RoughDirection

```csharp
TLatheGrooveRoughDirection RoughDirection { get; set; }
```

#### Property Value

 [TLatheGrooveRoughDirection](CAMAPI.ModelFormerLatheTypes.TLatheGrooveRoughDirection.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_RoughStepType"></a> RoughStepType

```csharp
TLatheGrooveStepType RoughStepType { get; set; }
```

#### Property Value

 [TLatheGrooveStepType](CAMAPI.ModelFormerLatheTypes.TLatheGrooveStepType.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_SafeDist"></a> SafeDist

```csharp
double SafeDist { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_Side"></a> Side

```csharp
TLatheGrooveSide Side { get; set; }
```

#### Property Value

 [TLatheGrooveSide](CAMAPI.ModelFormerLatheTypes.TLatheGrooveSide.md)

## Methods

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_GetAdjustStepIsDistance_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAdjustStepIsDistance\(out double, ref TExecuteContext\)

```csharp
bool GetAdjustStepIsDistance(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_GetAdjustStepIsPercent_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAdjustStepIsPercent\(out double, ref TExecuteContext\)

```csharp
bool GetAdjustStepIsPercent(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_GetCheckWorkpiece_System_Boolean__System_Double__"></a> GetCheckWorkpiece\(out bool, out double\)

```csharp
void GetCheckWorkpiece(out bool Enabled, out double StartEntryAmount)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`StartEntryAmount` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_GetCompensOffCut_System_Boolean__System_Double__"></a> GetCompensOffCut\(out bool, out double\)

```csharp
void GetCompensOffCut(out bool Enabled, out double Length)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Length` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_GetCompensOnCut_System_Boolean__System_Double__"></a> GetCompensOnCut\(out bool, out double\)

```csharp
void GetCompensOnCut(out bool Enabled, out double Length)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Length` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_GetMaxScallopIsDistance_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMaxScallopIsDistance\(out double, ref TExecuteContext\)

```csharp
bool GetMaxScallopIsDistance(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_GetMaxScallopIsPercent_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMaxScallopIsPercent\(out double, ref TExecuteContext\)

```csharp
bool GetMaxScallopIsPercent(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_GetRoughStepIsDistance_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetRoughStepIsDistance\(out double, ref TExecuteContext\)

```csharp
bool GetRoughStepIsDistance(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_GetRoughStepIsPercent_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetRoughStepIsPercent\(out double, ref TExecuteContext\)

```csharp
bool GetRoughStepIsPercent(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_GetRoughStock_System_Double__System_Double__System_Double__"></a> GetRoughStock\(out double, out double, out double\)

```csharp
void GetRoughStock(out double Radial, out double Axial, out double Profile)
```

#### Parameters

`Radial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Axial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Profile` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_SetAdjustStepIsDistance_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetAdjustStepIsDistance\(double, ref TExecuteContext\)

```csharp
void SetAdjustStepIsDistance(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_SetAdjustStepIsPercent_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetAdjustStepIsPercent\(double, ref TExecuteContext\)

```csharp
void SetAdjustStepIsPercent(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_SetCheckWorkpiece_System_Boolean_System_Double_"></a> SetCheckWorkpiece\(bool, double\)

```csharp
void SetCheckWorkpiece(bool Enabled, double StartEntryAmount)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`StartEntryAmount` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_SetCompensOffCut_System_Boolean_System_Double_"></a> SetCompensOffCut\(bool, double\)

```csharp
void SetCompensOffCut(bool Enabled, double Length)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Length` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_SetCompensOnCut_System_Boolean_System_Double_"></a> SetCompensOnCut\(bool, double\)

```csharp
void SetCompensOnCut(bool Enabled, double Length)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Length` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_SetMaxScallopIsDistance_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetMaxScallopIsDistance\(double, ref TExecuteContext\)

```csharp
void SetMaxScallopIsDistance(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_SetMaxScallopIsPercent_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetMaxScallopIsPercent\(double, ref TExecuteContext\)

```csharp
void SetMaxScallopIsPercent(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_SetRoughStepIsDistance_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetRoughStepIsDistance\(double, ref TExecuteContext\)

```csharp
void SetRoughStepIsDistance(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_SetRoughStepIsPercent_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetRoughStepIsPercent\(double, ref TExecuteContext\)

```csharp
void SetRoughStepIsPercent(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGroove_SetRoughStock_System_Double_System_Double_System_Double_"></a> SetRoughStock\(double, double, double\)

```csharp
void SetRoughStock(double Radial, double Axial, double Profile)
```

#### Parameters

`Radial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Axial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Profile` [double](https://learn.microsoft.com/dotnet/api/system.double)

