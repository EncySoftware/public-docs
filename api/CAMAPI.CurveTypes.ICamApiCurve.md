# <a id="CAMAPI_CurveTypes_ICamApiCurve"></a> Interface ICamApiCurve

Namespace: [CAMAPI.CurveTypes](CAMAPI.CurveTypes.md)  
Assembly: CAMAPI.CurveTypes.dll  

```csharp
[Guid("A774209C-C2F0-460E-830D-DCF20C90C81B")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiCurve
```

## Properties

### <a id="CAMAPI_CurveTypes_ICamApiCurve_Box"></a> Box

```csharp
TST3DBox Box { get; }
```

#### Property Value

 [TST3DBox](STTypes.TST3DBox.md)

### <a id="CAMAPI_CurveTypes_ICamApiCurve_FullLen"></a> FullLen

```csharp
double FullLen { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_CurveTypes_ICamApiCurve_IsClosed"></a> IsClosed

```csharp
bool IsClosed { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CurveTypes_ICamApiCurve_KnotPoint_System_Int32_"></a> KnotPoint\[int\]

```csharp
TST3DPoint KnotPoint[int i] { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_CurveTypes_ICamApiCurve_QntP"></a> QntP

```csharp
int QntP { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CurveTypes_ICamApiCurve_TMax"></a> TMax

```csharp
double TMax { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_CurveTypes_ICamApiCurve_TMin"></a> TMin

```csharp
double TMin { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMAPI_CurveTypes_ICamApiCurve_FindNearestPoint_STTypes_TST3DPoint_System_Double_System_Double_"></a> FindNearestPoint\(TST3DPoint, double, double\)

```csharp
double FindNearestPoint(TST3DPoint p, double t1, double t2)
```

#### Parameters

`p` [TST3DPoint](STTypes.TST3DPoint.md)

`t1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`t2` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_CurveTypes_ICamApiCurve_Get_Len_System_Double_System_Double_"></a> Get\_Len\(double, double\)

```csharp
double Get_Len(double t1, double t2)
```

#### Parameters

`t1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`t2` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_CurveTypes_ICamApiCurve_Get_Point_System_Double_"></a> Get\_Point\(double\)

```csharp
TST3DPoint Get_Point(double t)
```

#### Parameters

`t` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_CurveTypes_ICamApiCurve_Get_UnitTangent_System_Double_System_Boolean_"></a> Get\_UnitTangent\(double, bool\)

```csharp
TST3DPoint Get_UnitTangent(double t, bool IsForward)
```

#### Parameters

`t` [double](https://learn.microsoft.com/dotnet/api/system.double)

`IsForward` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_CurveTypes_ICamApiCurve_Inverse"></a> Inverse\(\)

```csharp
void Inverse()
```

### <a id="CAMAPI_CurveTypes_ICamApiCurve_LenToParameter_System_Double_"></a> LenToParameter\(double\)

```csharp
double LenToParameter(double Len)
```

#### Parameters

`Len` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_CurveTypes_ICamApiCurve_MakeStepByLen_System_Double_System_Double_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> MakeStepByLen\(double, double, out double, out TResultStatus\)

```csharp
double MakeStepByLen(double t, double step, out double Residual, out TResultStatus ResultStatus)
```

#### Parameters

`t` [double](https://learn.microsoft.com/dotnet/api/system.double)

`step` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Residual` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_CurveTypes_ICamApiCurve_SavePartToReceiver_CAMAPI_CurveTypes_ICamApiAbstractCurveReceiver_System_Double_System_Double_System_Double_"></a> SavePartToReceiver\(ICamApiAbstractCurveReceiver, double, double, double\)

```csharp
void SavePartToReceiver(ICamApiAbstractCurveReceiver Receiver, double t1, double t2, double Tol)
```

#### Parameters

`Receiver` [ICamApiAbstractCurveReceiver](CAMAPI.CurveTypes.ICamApiAbstractCurveReceiver.md)

`t1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`t2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

