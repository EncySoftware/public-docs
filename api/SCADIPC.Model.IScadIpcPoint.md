# <a id="SCADIPC_Model_IScadIpcPoint"></a> Interface IScadIpcPoint

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("69C57728-712E-502F-BA64-1505F3BF9784")]
public interface IScadIpcPoint
```

## Methods

### <a id="SCADIPC_Model_IScadIpcPoint_GetInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInfo\(ref TExecuteContext\)

```csharp
TScadApiPointInfo GetInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiPointInfo](SCADAPI.Model.TScadApiPointInfo.md)

### <a id="SCADIPC_Model_IScadIpcPoint_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcPoint_SetPosition_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetPosition\(double, double, ref TExecuteContext\)

```csharp
void SetPosition(double X, double Y, ref TExecuteContext ExecuteContext)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

