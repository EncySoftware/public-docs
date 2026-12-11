# <a id="CAMIPC_CurveTypes_ICamIpcAbstractCurveReceiver"></a> Interface ICamIpcAbstractCurveReceiver

Namespace: [CAMIPC.CurveTypes](CAMIPC.CurveTypes.md)  
Assembly: CAMIPC.CurveTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("D315E1F5-2ED6-493E-BA3C-7CDE84645EB5")]
public interface ICamIpcAbstractCurveReceiver
```

## Methods

### <a id="CAMIPC_CurveTypes_ICamIpcAbstractCurveReceiver_CutTo3D_STTypes_TST3DPoint_CAMIPC_ExecuteContext_TExecuteContext__"></a> CutTo3D\(TST3DPoint, ref TExecuteContext\)

```csharp
void CutTo3D(TST3DPoint p, ref TExecuteContext ExecuteContext)
```

#### Parameters

`p` [TST3DPoint](STTypes.TST3DPoint.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_CurveTypes_ICamIpcAbstractCurveReceiver_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_CurveTypes_ICamIpcAbstractCurveReceiver_StartCurve3D_STTypes_TST3DPoint_CAMIPC_ExecuteContext_TExecuteContext__"></a> StartCurve3D\(TST3DPoint, ref TExecuteContext\)

```csharp
void StartCurve3D(TST3DPoint p, ref TExecuteContext ExecuteContext)
```

#### Parameters

`p` [TST3DPoint](STTypes.TST3DPoint.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_CurveTypes_ICamIpcAbstractCurveReceiver_StopCurve_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> StopCurve\(bool, ref TExecuteContext\)

```csharp
void StopCurve(bool IsClosed, ref TExecuteContext ExecuteContext)
```

#### Parameters

`IsClosed` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

