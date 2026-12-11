# <a id="SCADIPC_Model_IScadIpcSplineGeometry"></a> Interface IScadIpcSplineGeometry

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("B5B39849-3526-5613-BEA7-D0BFC964A9B3")]
public interface IScadIpcSplineGeometry
```

## Methods

### <a id="SCADIPC_Model_IScadIpcSplineGeometry_AddPoint_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddPoint\(double, double, ref TExecuteContext\)

```csharp
void AddPoint(double X, double Y, ref TExecuteContext ExecuteContext)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcSplineGeometry_Clear_CAMIPC_ExecuteContext_TExecuteContext__"></a> Clear\(ref TExecuteContext\)

```csharp
void Clear(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcSplineGeometry_GetCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCount\(ref TExecuteContext\)

```csharp
int GetCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_Model_IScadIpcSplineGeometry_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcSplineGeometry_GetPoint_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPoint\(int, ref TExecuteContext\)

```csharp
TST2DPoint GetPoint(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

