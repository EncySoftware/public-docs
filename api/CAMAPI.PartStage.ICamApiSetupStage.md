# <a id="CAMAPI_PartStage_ICamApiSetupStage"></a> Interface ICamApiSetupStage

Namespace: [CAMAPI.PartStage](CAMAPI.PartStage.md)  
Assembly: CAMAPI.PartStage.dll  

```csharp
[Guid("976F8592-6C3B-4007-86F7-3E781703F118")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiSetupStage
```

## Properties

### <a id="CAMAPI_PartStage_ICamApiSetupStage_Machine"></a> Machine

```csharp
ICamApiMachine Machine { get; }
```

#### Property Value

 [ICamApiMachine](CAMAPI.Machine.ICamApiMachine.md)

### <a id="CAMAPI_PartStage_ICamApiSetupStage_SetupStageIndex"></a> SetupStageIndex

```csharp
int SetupStageIndex { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_PartStage_ICamApiSetupStage_SetToolConnector_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SetToolConnector\(string, string, out TResultStatus\)

```csharp
void SetToolConnector(string ToolID, string ConnectorID, out TResultStatus ResultStatus)
```

#### Parameters

`ToolID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ConnectorID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

