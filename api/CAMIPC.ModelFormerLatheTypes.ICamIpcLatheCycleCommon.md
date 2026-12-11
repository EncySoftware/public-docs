# <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleCommon"></a> Interface ICamIpcLatheCycleCommon

Namespace: [CAMIPC.ModelFormerLatheTypes](CAMIPC.ModelFormerLatheTypes.md)  
Assembly: CAMIPC.ModelFormerLatheTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("9C68C11E-168C-4720-B37E-DB74AC92EA31")]
public interface ICamIpcLatheCycleCommon
```

## Properties

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleCommon_InterpolationTolerance"></a> InterpolationTolerance

```csharp
double InterpolationTolerance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleCommon_Inverted"></a> Inverted

```csharp
bool Inverted { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleCommon_MachineUnderAxis"></a> MachineUnderAxis

```csharp
bool MachineUnderAxis { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleCommon_MachiningSide"></a> MachiningSide

```csharp
TLatheMachiningSide MachiningSide { get; set; }
```

#### Property Value

 [TLatheMachiningSide](CAMAPI.ModelFormerLatheTypes.TLatheMachiningSide.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleCommon_RoundingRadius"></a> RoundingRadius

```csharp
double RoundingRadius { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleCommon_GetFinishPassStock_System_Double__System_Double__System_Double__"></a> GetFinishPassStock\(out double, out double, out double\)

```csharp
void GetFinishPassStock(out double Radial, out double Axial, out double Profile)
```

#### Parameters

`Radial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Axial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Profile` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleCommon_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleCommon_GetIsToolAnglesAbsolute_CAMIPC_ExecuteContext_TExecuteContext__System_Double__System_Double__"></a> GetIsToolAnglesAbsolute\(ref TExecuteContext, out double, out double\)

```csharp
bool GetIsToolAnglesAbsolute(ref TExecuteContext ExecuteContext, out double RestrictAngle1, out double RestrictAngle2)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

`RestrictAngle1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`RestrictAngle2` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleCommon_GetIsToolAnglesAll_CAMIPC_ExecuteContext_TExecuteContext__System_Double__System_Double__"></a> GetIsToolAnglesAll\(ref TExecuteContext, out double, out double\)

```csharp
bool GetIsToolAnglesAll(ref TExecuteContext ExecuteContext, out double BackClearanceAngle, out double FrontClearanceAngle)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

`BackClearanceAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`FrontClearanceAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleCommon_GetIsToolAnglesFlat_CAMIPC_ExecuteContext_TExecuteContext__System_Double__"></a> GetIsToolAnglesFlat\(ref TExecuteContext, out double\)

```csharp
bool GetIsToolAnglesFlat(ref TExecuteContext ExecuteContext, out double BackClearanceAngle)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

`BackClearanceAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleCommon_GetIsToolAnglesGroove_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsToolAnglesGroove\(ref TExecuteContext\)

```csharp
bool GetIsToolAnglesGroove(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleCommon_GetIsToolAnglesOff_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsToolAnglesOff\(ref TExecuteContext\)

```csharp
bool GetIsToolAnglesOff(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleCommon_GetIsToolAnglesSteeply_CAMIPC_ExecuteContext_TExecuteContext__System_Double__"></a> GetIsToolAnglesSteeply\(ref TExecuteContext, out double\)

```csharp
bool GetIsToolAnglesSteeply(ref TExecuteContext ExecuteContext, out double FrontClearanceAngle)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

`FrontClearanceAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleCommon_GetIsToolAnglesWithoutPlunge_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsToolAnglesWithoutPlunge\(ref TExecuteContext\)

```csharp
bool GetIsToolAnglesWithoutPlunge(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleCommon_SetFinishPassStock_System_Double_System_Double_System_Double_"></a> SetFinishPassStock\(double, double, double\)

```csharp
void SetFinishPassStock(double Radial, double Axial, double Profile)
```

#### Parameters

`Radial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Axial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Profile` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleCommon_SetToolAnglesAbsolute_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetToolAnglesAbsolute\(double, double, ref TExecuteContext\)

```csharp
void SetToolAnglesAbsolute(double RestrictAngle1, double RestrictAngle2, ref TExecuteContext ExecuteContext)
```

#### Parameters

`RestrictAngle1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`RestrictAngle2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleCommon_SetToolAnglesAll_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetToolAnglesAll\(double, double, ref TExecuteContext\)

```csharp
void SetToolAnglesAll(double BackClearanceAngle, double FrontClearanceAngle, ref TExecuteContext ExecuteContext)
```

#### Parameters

`BackClearanceAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`FrontClearanceAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleCommon_SetToolAnglesFlat_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetToolAnglesFlat\(double, ref TExecuteContext\)

```csharp
void SetToolAnglesFlat(double BackClearanceAngle, ref TExecuteContext ExecuteContext)
```

#### Parameters

`BackClearanceAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleCommon_SetToolAnglesGroove_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetToolAnglesGroove\(ref TExecuteContext\)

```csharp
void SetToolAnglesGroove(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleCommon_SetToolAnglesOff_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetToolAnglesOff\(ref TExecuteContext\)

```csharp
void SetToolAnglesOff(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleCommon_SetToolAnglesSteeply_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetToolAnglesSteeply\(double, ref TExecuteContext\)

```csharp
void SetToolAnglesSteeply(double FrontClearanceAngle, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FrontClearanceAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleCommon_SetToolAnglesWithoutPlunge_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetToolAnglesWithoutPlunge\(ref TExecuteContext\)

```csharp
void SetToolAnglesWithoutPlunge(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

