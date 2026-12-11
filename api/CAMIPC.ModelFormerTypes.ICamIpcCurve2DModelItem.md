# <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem"></a> Interface ICamIpcCurve2DModelItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("9696190C-41E0-413A-80F7-5EED263F3FB1")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcCurve2DModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem_Compensated"></a> Compensated

```csharp
bool Compensated { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem_Compensation"></a> Compensation

```csharp
bool Compensation { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem_EndLimit"></a> EndLimit

```csharp
TST3DPoint EndLimit { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem_IsInverted"></a> IsInverted

```csharp
bool IsInverted { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem_IsLeft"></a> IsLeft

```csharp
bool IsLeft { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem_IsStartPointFixed"></a> IsStartPointFixed

```csharp
bool IsStartPointFixed { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem_StartLimit"></a> StartLimit

```csharp
TST3DPoint StartLimit { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem_StartPoint"></a> StartPoint

```csharp
TST3DPoint StartPoint { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem_WithReturn"></a> WithReturn

```csharp
bool WithReturn { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem_GetTrimmedCurve_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetTrimmedCurve\(ref TExecuteContext\)

```csharp
ICamIpcCurve GetTrimmedCurve(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcCurve](CAMIPC.CurveTypes.ICamIpcCurve.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem_GetUntrimmedCurve_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetUntrimmedCurve\(ref TExecuteContext\)

```csharp
ICamIpcCurve GetUntrimmedCurve(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcCurve](CAMIPC.CurveTypes.ICamIpcCurve.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem_ResetStartPoint_CAMIPC_ExecuteContext_TExecuteContext__"></a> ResetStartPoint\(ref TExecuteContext\)

```csharp
void ResetStartPoint(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem_SetEndLimit_STTypes_TST3DPoint_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetEndLimit\(TST3DPoint, ref TExecuteContext\)

```csharp
void SetEndLimit(TST3DPoint Point, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Point` [TST3DPoint](STTypes.TST3DPoint.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem_SetStartLimit_STTypes_TST3DPoint_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetStartLimit\(TST3DPoint, ref TExecuteContext\)

```csharp
void SetStartLimit(TST3DPoint Point, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Point` [TST3DPoint](STTypes.TST3DPoint.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItem_SetStartPoint_STTypes_TST3DPoint_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetStartPoint\(TST3DPoint, ref TExecuteContext\)

```csharp
void SetStartPoint(TST3DPoint Point, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Point` [TST3DPoint](STTypes.TST3DPoint.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

