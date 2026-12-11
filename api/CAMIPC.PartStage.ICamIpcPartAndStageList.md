# <a id="CAMIPC_PartStage_ICamIpcPartAndStageList"></a> Interface ICamIpcPartAndStageList

Namespace: [CAMIPC.PartStage](CAMIPC.PartStage.md)  
Assembly: CAMIPC.PartStage.dll  

```csharp
[Guid("B7A0FCAE-DE36-4576-8B03-248634CF4858")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcPartAndStageList
```

## Properties

### <a id="CAMIPC_PartStage_ICamIpcPartAndStageList_Part_System_Int32_"></a> Part\[int\]

```csharp
ICamIpcPart Part[int Index] { get; }
```

#### Property Value

 [ICamIpcPart](CAMIPC.PartStage.ICamIpcPart.md)

### <a id="CAMIPC_PartStage_ICamIpcPartAndStageList_PartsCount"></a> PartsCount

```csharp
int PartsCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_PartStage_ICamIpcPartAndStageList_SetupStage_System_Int32_"></a> SetupStage\[int\]

```csharp
ICamIpcSetupStage SetupStage[int Index] { get; }
```

#### Property Value

 [ICamIpcSetupStage](CAMIPC.PartStage.ICamIpcSetupStage.md)

### <a id="CAMIPC_PartStage_ICamIpcPartAndStageList_SetupStagesCount"></a> SetupStagesCount

```csharp
int SetupStagesCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_PartStage_ICamIpcPartAndStageList_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_PartStage_ICamIpcPartAndStageList_GetPartStage_System_Int32_System_Int32_"></a> GetPartStage\(int, int\)

```csharp
ICamIpcPartStage GetPartStage(int PartIndex, int SetupStageIndex)
```

#### Parameters

`PartIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`SetupStageIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamIpcPartStage](CAMIPC.PartStage.ICamIpcPartStage.md)

