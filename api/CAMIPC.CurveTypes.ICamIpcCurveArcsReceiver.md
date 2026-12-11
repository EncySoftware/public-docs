# <a id="CAMIPC_CurveTypes_ICamIpcCurveArcsReceiver"></a> Interface ICamIpcCurveArcsReceiver

Namespace: [CAMIPC.CurveTypes](CAMIPC.CurveTypes.md)  
Assembly: CAMIPC.CurveTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("A426FF61-4389-4397-8BC4-D5008527207B")]
public interface ICamIpcCurveArcsReceiver
```

## Methods

### <a id="CAMIPC_CurveTypes_ICamIpcCurveArcsReceiver_AddCircle_STTypes_TST3DPoint_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddCircle\(TST3DPoint, double, ref TExecuteContext\)

```csharp
void AddCircle(TST3DPoint pc, double R, ref TExecuteContext ExecuteContext)
```

#### Parameters

`pc` [TST3DPoint](STTypes.TST3DPoint.md)

`R` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_CurveTypes_ICamIpcCurveArcsReceiver_ArcTo3D_STTypes_TST3DPoint_STTypes_TST3DPoint_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> ArcTo3D\(TST3DPoint, TST3DPoint, double, ref TExecuteContext\)

```csharp
void ArcTo3D(TST3DPoint pc, TST3DPoint ep, double R, ref TExecuteContext ExecuteContext)
```

#### Parameters

`pc` [TST3DPoint](STTypes.TST3DPoint.md)

`ep` [TST3DPoint](STTypes.TST3DPoint.md)

`R` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_CurveTypes_ICamIpcCurveArcsReceiver_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

