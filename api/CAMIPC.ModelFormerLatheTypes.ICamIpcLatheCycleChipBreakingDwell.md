# <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleChipBreakingDwell"></a> Interface ICamIpcLatheCycleChipBreakingDwell

Namespace: [CAMIPC.ModelFormerLatheTypes](CAMIPC.ModelFormerLatheTypes.md)  
Assembly: CAMIPC.ModelFormerLatheTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("71B5E8E7-086E-4A94-92B4-FA5201613737")]
public interface ICamIpcLatheCycleChipBreakingDwell
```

## Properties

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleChipBreakingDwell_DwellMode"></a> DwellMode

```csharp
TLatheChipBreakingDwellMode DwellMode { get; set; }
```

#### Property Value

 [TLatheChipBreakingDwellMode](CAMAPI.ModelFormerLatheTypes.TLatheChipBreakingDwellMode.md)

## Methods

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleChipBreakingDwell_GetDwellIsOff_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetDwellIsOff\(ref TExecuteContext\)

```csharp
bool GetDwellIsOff(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleChipBreakingDwell_GetDwellIsRevolution_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetDwellIsRevolution\(out double, ref TExecuteContext\)

```csharp
bool GetDwellIsRevolution(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleChipBreakingDwell_GetDwellIsSecond_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetDwellIsSecond\(out double, ref TExecuteContext\)

```csharp
bool GetDwellIsSecond(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleChipBreakingDwell_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleChipBreakingDwell_SetDwellIsOff_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetDwellIsOff\(ref TExecuteContext\)

```csharp
void SetDwellIsOff(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleChipBreakingDwell_SetDwellIsRevolution_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetDwellIsRevolution\(double, ref TExecuteContext\)

```csharp
void SetDwellIsRevolution(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleChipBreakingDwell_SetDwellIsSecond_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetDwellIsSecond\(double, ref TExecuteContext\)

```csharp
void SetDwellIsSecond(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

