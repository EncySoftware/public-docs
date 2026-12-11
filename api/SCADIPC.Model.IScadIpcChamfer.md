# <a id="SCADIPC_Model_IScadIpcChamfer"></a> Interface IScadIpcChamfer

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[Guid("5F2AF386-82FE-5B05-B6DF-731F481A1830")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadIpcChamfer
```

## Methods

### <a id="SCADIPC_Model_IScadIpcChamfer_GetInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInfo\(ref TExecuteContext\)

```csharp
TScadApiCornerInfo GetInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiCornerInfo](SCADAPI.Model.TScadApiCornerInfo.md)

### <a id="SCADIPC_Model_IScadIpcChamfer_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcChamfer_SetSize_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetSize\(double, ref TExecuteContext\)

```csharp
void SetSize(double Size, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Size` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

