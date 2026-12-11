# <a id="SCADIPC_Model_IScadIpcFillet"></a> Interface IScadIpcFillet

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("EC797572-8FD9-581B-9E07-8219A69DD93E")]
public interface IScadIpcFillet
```

## Methods

### <a id="SCADIPC_Model_IScadIpcFillet_GetInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInfo\(ref TExecuteContext\)

```csharp
TScadApiCornerInfo GetInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiCornerInfo](SCADAPI.Model.TScadApiCornerInfo.md)

### <a id="SCADIPC_Model_IScadIpcFillet_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcFillet_SetSize_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetSize\(double, ref TExecuteContext\)

```csharp
void SetSize(double Size, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Size` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

