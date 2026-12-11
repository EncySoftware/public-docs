# <a id="CAMIPC_CurveTypes_ICamIpcAbstractNurbsCurve"></a> Interface ICamIpcAbstractNurbsCurve

Namespace: [CAMIPC.CurveTypes](CAMIPC.CurveTypes.md)  
Assembly: CAMIPC.CurveTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("2E61B353-38C0-4FCE-A74F-240EEB1773B2")]
public interface ICamIpcAbstractNurbsCurve
```

## Properties

### <a id="CAMIPC_CurveTypes_ICamIpcAbstractNurbsCurve_CP_System_Int32_"></a> CP\[int\]

```csharp
TST3DPoint CP[int i] { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_CurveTypes_ICamIpcAbstractNurbsCurve_CPCount"></a> CPCount

```csharp
int CPCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_CurveTypes_ICamIpcAbstractNurbsCurve_CW_System_Int32_"></a> CW\[int\]

```csharp
double CW[int i] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_CurveTypes_ICamIpcAbstractNurbsCurve_Degree"></a> Degree

```csharp
int Degree { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_CurveTypes_ICamIpcAbstractNurbsCurve_Is3d"></a> Is3d

```csharp
bool Is3d { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_CurveTypes_ICamIpcAbstractNurbsCurve_IsRational"></a> IsRational

```csharp
bool IsRational { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_CurveTypes_ICamIpcAbstractNurbsCurve_Knot_System_Int32_"></a> Knot\[int\]

```csharp
double Knot[int i] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_CurveTypes_ICamIpcAbstractNurbsCurve_KnotCount"></a> KnotCount

```csharp
int KnotCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_CurveTypes_ICamIpcAbstractNurbsCurve_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

