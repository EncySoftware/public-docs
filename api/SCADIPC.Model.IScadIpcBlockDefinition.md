# <a id="SCADIPC_Model_IScadIpcBlockDefinition"></a> Interface IScadIpcBlockDefinition

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("EDC84777-15C8-5154-AFD6-9EED308EEE32")]
public interface IScadIpcBlockDefinition
```

## Methods

### <a id="SCADIPC_Model_IScadIpcBlockDefinition_GetInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInfo\(ref TExecuteContext\)

```csharp
TScadApiBlockDefinitionInfo GetInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiBlockDefinitionInfo](SCADAPI.Model.TScadApiBlockDefinitionInfo.md)

### <a id="SCADIPC_Model_IScadIpcBlockDefinition_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcBlockDefinition_Insert_System_Int64_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> Insert\(long, double, double, double, ref TExecuteContext\)

```csharp
IScadIpcObject Insert(long PlaneId, double X, double Y, double Rotation, ref TExecuteContext ExecuteContext)
```

#### Parameters

`PlaneId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Rotation` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

