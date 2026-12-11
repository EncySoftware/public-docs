# <a id="SCADIPC_Model_IScadIpcLine"></a> Interface IScadIpcLine

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[Guid("47E7BD3B-901A-5CA9-8A7D-F7099E6BEC86")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadIpcLine
```

## Methods

### <a id="SCADIPC_Model_IScadIpcLine_GetInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInfo\(ref TExecuteContext\)

```csharp
TScadApiLineInfo GetInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiLineInfo](SCADAPI.Model.TScadApiLineInfo.md)

### <a id="SCADIPC_Model_IScadIpcLine_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcLine_SetEndpoints_System_Double_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetEndpoints\(double, double, double, double, ref TExecuteContext\)

```csharp
void SetEndpoints(double X1, double Y1, double X2, double Y2, ref TExecuteContext ExecuteContext)
```

#### Parameters

`X1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`X2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

