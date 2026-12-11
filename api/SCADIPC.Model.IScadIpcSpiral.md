# <a id="SCADIPC_Model_IScadIpcSpiral"></a> Interface IScadIpcSpiral

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[Guid("114E359A-A8F8-5243-9C09-30BB9D3BD309")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadIpcSpiral
```

## Methods

### <a id="SCADIPC_Model_IScadIpcSpiral_GetInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInfo\(ref TExecuteContext\)

```csharp
TScadApiSpiralInfo GetInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiSpiralInfo](SCADAPI.Model.TScadApiSpiralInfo.md)

### <a id="SCADIPC_Model_IScadIpcSpiral_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcSpiral_SetGeometry_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Int32_System_Boolean_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetGeometry\(double, double, double, double, double, double, int, bool, double, ref TExecuteContext\)

```csharp
void SetGeometry(double CenterX, double CenterY, double StartX, double StartY, double EndX, double EndY, int Loops, bool CounterClockwise, double Deviation, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CenterX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CenterY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`EndX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`EndY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Loops` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`CounterClockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Deviation` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

