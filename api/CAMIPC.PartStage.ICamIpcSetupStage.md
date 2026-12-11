# <a id="CAMIPC_PartStage_ICamIpcSetupStage"></a> Interface ICamIpcSetupStage

Namespace: [CAMIPC.PartStage](CAMIPC.PartStage.md)  
Assembly: CAMIPC.PartStage.dll  

```csharp
[Guid("D919B554-99C7-4916-9A7C-F1686AF89B0E")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcSetupStage
```

## Properties

### <a id="CAMIPC_PartStage_ICamIpcSetupStage_Machine"></a> Machine

```csharp
ICamIpcMachine Machine { get; }
```

#### Property Value

 [ICamIpcMachine](CAMIPC.Machine.ICamIpcMachine.md)

### <a id="CAMIPC_PartStage_ICamIpcSetupStage_SetupStageIndex"></a> SetupStageIndex

```csharp
int SetupStageIndex { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_PartStage_ICamIpcSetupStage_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_PartStage_ICamIpcSetupStage_SetToolConnector_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetToolConnector\(string, string, ref TExecuteContext\)

```csharp
void SetToolConnector(string ToolID, string ConnectorID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ToolID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ConnectorID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

