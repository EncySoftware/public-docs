# <a id="SCADIPC_Model_IScadIpcArc"></a> Interface IScadIpcArc

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[Guid("7CE9CBAE-F26B-54DF-B29C-6F07484F060D")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadIpcArc
```

## Methods

### <a id="SCADIPC_Model_IScadIpcArc_GetInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInfo\(ref TExecuteContext\)

```csharp
TScadApiArcInfo GetInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiArcInfo](SCADAPI.Model.TScadApiArcInfo.md)

### <a id="SCADIPC_Model_IScadIpcArc_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcArc_SetGeometry_System_Double_System_Double_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetGeometry\(double, double, double, double, double, ref TExecuteContext\)

```csharp
void SetGeometry(double CenterX, double CenterY, double Radius, double StartAngle, double SweepAngle, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CenterX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CenterY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`SweepAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

