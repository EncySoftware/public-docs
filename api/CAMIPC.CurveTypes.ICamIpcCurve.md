# <a id="CAMIPC_CurveTypes_ICamIpcCurve"></a> Interface ICamIpcCurve

Namespace: [CAMIPC.CurveTypes](CAMIPC.CurveTypes.md)  
Assembly: CAMIPC.CurveTypes.dll  

```csharp
[Guid("03D876BF-FD11-41A7-A613-4997CAAFA80C")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcCurve
```

## Properties

### <a id="CAMIPC_CurveTypes_ICamIpcCurve_Box"></a> Box

```csharp
TST3DBox Box { get; }
```

#### Property Value

 [TST3DBox](STTypes.TST3DBox.md)

### <a id="CAMIPC_CurveTypes_ICamIpcCurve_FullLen"></a> FullLen

```csharp
double FullLen { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_CurveTypes_ICamIpcCurve_IsClosed"></a> IsClosed

```csharp
bool IsClosed { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_CurveTypes_ICamIpcCurve_KnotPoint_System_Int32_"></a> KnotPoint\[int\]

```csharp
TST3DPoint KnotPoint[int i] { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_CurveTypes_ICamIpcCurve_QntP"></a> QntP

```csharp
int QntP { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_CurveTypes_ICamIpcCurve_TMax"></a> TMax

```csharp
double TMax { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_CurveTypes_ICamIpcCurve_TMin"></a> TMin

```csharp
double TMin { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_CurveTypes_ICamIpcCurve_Get_Len_System_Double_System_Double_"></a> Get\_Len\(double, double\)

```csharp
double Get_Len(double t1, double t2)
```

#### Parameters

`t1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`t2` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_CurveTypes_ICamIpcCurve_Get_Point_System_Double_"></a> Get\_Point\(double\)

```csharp
TST3DPoint Get_Point(double t)
```

#### Parameters

`t` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_CurveTypes_ICamIpcCurve_Get_UnitTangent_System_Double_System_Boolean_"></a> Get\_UnitTangent\(double, bool\)

```csharp
TST3DPoint Get_UnitTangent(double t, bool IsForward)
```

#### Parameters

`t` [double](https://learn.microsoft.com/dotnet/api/system.double)

`IsForward` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_CurveTypes_ICamIpcCurve_LenToParameter_System_Double_"></a> LenToParameter\(double\)

```csharp
double LenToParameter(double Len)
```

#### Parameters

`Len` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_CurveTypes_ICamIpcCurve_MakeStepByLen_System_Double_System_Double_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> MakeStepByLen\(double, double, out double, ref TExecuteContext\)

```csharp
double MakeStepByLen(double t, double step, out double Residual, ref TExecuteContext ExecuteContext)
```

#### Parameters

`t` [double](https://learn.microsoft.com/dotnet/api/system.double)

`step` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Residual` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_CurveTypes_ICamIpcCurve_SavePartToReceiver_CAMIPC_CurveTypes_ICamIpcAbstractCurveReceiver_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SavePartToReceiver\(ICamIpcAbstractCurveReceiver, double, double, double, ref TExecuteContext\)

```csharp
void SavePartToReceiver(ICamIpcAbstractCurveReceiver Receiver, double t1, double t2, double Tol, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Receiver` [ICamIpcAbstractCurveReceiver](CAMIPC.CurveTypes.ICamIpcAbstractCurveReceiver.md)

`t1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`t2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

