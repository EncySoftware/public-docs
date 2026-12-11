# <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzag"></a> Interface ICamIpcLatheCycleZigzag

Namespace: [CAMIPC.ModelFormerLatheTypes](CAMIPC.ModelFormerLatheTypes.md)  
Assembly: CAMIPC.ModelFormerLatheTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("F609FD7D-A63D-485C-8987-1981E5FBDDF9")]
public interface ICamIpcLatheCycleZigzag
```

## Properties

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzag_AdjustStepEnabled"></a> AdjustStepEnabled

```csharp
bool AdjustStepEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzag_AdjustStepType"></a> AdjustStepType

```csharp
TLatheGrooveStepType AdjustStepType { get; set; }
```

#### Property Value

 [TLatheGrooveStepType](CAMAPI.ModelFormerLatheTypes.TLatheGrooveStepType.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzag_ArcRollMode"></a> ArcRollMode

```csharp
bool ArcRollMode { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzag_FinishDirection"></a> FinishDirection

```csharp
TLatheFinishDirection FinishDirection { get; set; }
```

#### Property Value

 [TLatheFinishDirection](CAMAPI.ModelFormerLatheTypes.TLatheFinishDirection.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzag_LengthCorrector"></a> LengthCorrector

```csharp
TLatheLengthCorrector LengthCorrector { get; set; }
```

#### Property Value

 [TLatheLengthCorrector](CAMAPI.ModelFormerLatheTypes.TLatheLengthCorrector.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzag_Passes"></a> Passes

```csharp
TLatheZigzagPasses Passes { get; set; }
```

#### Property Value

 [TLatheZigzagPasses](CAMAPI.ModelFormerLatheTypes.TLatheZigzagPasses.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzag_RoughStepType"></a> RoughStepType

```csharp
TLatheGrooveStepType RoughStepType { get; set; }
```

#### Property Value

 [TLatheGrooveStepType](CAMAPI.ModelFormerLatheTypes.TLatheGrooveStepType.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzag_SafeDist"></a> SafeDist

```csharp
double SafeDist { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzag_WidthCompensationType"></a> WidthCompensationType

```csharp
TLatheWidthCompensationType WidthCompensationType { get; set; }
```

#### Property Value

 [TLatheWidthCompensationType](CAMAPI.ModelFormerLatheTypes.TLatheWidthCompensationType.md)

## Methods

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzag_GetAdjustStepIsDistance_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAdjustStepIsDistance\(out double, ref TExecuteContext\)

```csharp
bool GetAdjustStepIsDistance(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzag_GetAdjustStepIsPercent_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAdjustStepIsPercent\(out double, ref TExecuteContext\)

```csharp
bool GetAdjustStepIsPercent(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzag_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzag_GetRoughStepIsDistance_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetRoughStepIsDistance\(out double, ref TExecuteContext\)

```csharp
bool GetRoughStepIsDistance(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzag_GetRoughStepIsPercent_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetRoughStepIsPercent\(out double, ref TExecuteContext\)

```csharp
bool GetRoughStepIsPercent(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzag_GetRoughStock_System_Double__System_Double__System_Double__"></a> GetRoughStock\(out double, out double, out double\)

```csharp
void GetRoughStock(out double Radial, out double Axial, out double Profile)
```

#### Parameters

`Radial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Axial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Profile` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzag_SetAdjustStepIsDistance_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetAdjustStepIsDistance\(double, ref TExecuteContext\)

```csharp
void SetAdjustStepIsDistance(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzag_SetAdjustStepIsPercent_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetAdjustStepIsPercent\(double, ref TExecuteContext\)

```csharp
void SetAdjustStepIsPercent(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzag_SetRoughStepIsDistance_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetRoughStepIsDistance\(double, ref TExecuteContext\)

```csharp
void SetRoughStepIsDistance(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzag_SetRoughStepIsPercent_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetRoughStepIsPercent\(double, ref TExecuteContext\)

```csharp
void SetRoughStepIsPercent(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzag_SetRoughStock_System_Double_System_Double_System_Double_"></a> SetRoughStock\(double, double, double\)

```csharp
void SetRoughStock(double Radial, double Axial, double Profile)
```

#### Parameters

`Radial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Axial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Profile` [double](https://learn.microsoft.com/dotnet/api/system.double)

