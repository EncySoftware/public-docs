# <a id="SCADIPC_Model_IScadIpcSpline"></a> Interface IScadIpcSpline

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("33551ADA-BB99-5572-9F4C-753956987627")]
public interface IScadIpcSpline
```

## Methods

### <a id="SCADIPC_Model_IScadIpcSpline_GetInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInfo\(ref TExecuteContext\)

```csharp
TScadApiSplineInfo GetInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiSplineInfo](SCADAPI.Model.TScadApiSplineInfo.md)

### <a id="SCADIPC_Model_IScadIpcSpline_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcSpline_GetPoint_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPoint\(int, ref TExecuteContext\)

```csharp
TST2DPoint GetPoint(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

### <a id="SCADIPC_Model_IScadIpcSpline_SetGeometry_SCADIPC_Model_IScadIpcSplineGeometry_System_Boolean_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetGeometry\(IScadIpcSplineGeometry, bool, double, double, double, ref TExecuteContext\)

```csharp
void SetGeometry(IScadIpcSplineGeometry Geometry, bool Closed, double ApproximationTolerance, double InAngle, double OutAngle, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Geometry` [IScadIpcSplineGeometry](SCADIPC.Model.IScadIpcSplineGeometry.md)

`Closed` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ApproximationTolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`InAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`OutAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

