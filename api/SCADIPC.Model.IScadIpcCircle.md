# <a id="SCADIPC_Model_IScadIpcCircle"></a> Interface IScadIpcCircle

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("251269B9-0528-588E-A5C4-703B8A07DA7A")]
public interface IScadIpcCircle
```

## Methods

### <a id="SCADIPC_Model_IScadIpcCircle_GetInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInfo\(ref TExecuteContext\)

```csharp
TScadApiCircleInfo GetInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiCircleInfo](SCADAPI.Model.TScadApiCircleInfo.md)

### <a id="SCADIPC_Model_IScadIpcCircle_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcCircle_SetGeometry_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetGeometry\(double, double, double, ref TExecuteContext\)

```csharp
void SetGeometry(double CenterX, double CenterY, double Radius, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CenterX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CenterY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

