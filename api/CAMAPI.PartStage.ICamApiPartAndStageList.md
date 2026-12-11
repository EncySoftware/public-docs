# <a id="CAMAPI_PartStage_ICamApiPartAndStageList"></a> Interface ICamApiPartAndStageList

Namespace: [CAMAPI.PartStage](CAMAPI.PartStage.md)  
Assembly: CAMAPI.PartStage.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("619ECB86-E9D4-4096-9080-19E276D6B8FF")]
public interface ICamApiPartAndStageList
```

## Properties

### <a id="CAMAPI_PartStage_ICamApiPartAndStageList_Part_System_Int32_"></a> Part\[int\]

```csharp
ICamApiPart Part[int Index] { get; }
```

#### Property Value

 [ICamApiPart](CAMAPI.PartStage.ICamApiPart.md)

### <a id="CAMAPI_PartStage_ICamApiPartAndStageList_PartsCount"></a> PartsCount

```csharp
int PartsCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_PartStage_ICamApiPartAndStageList_SetupStage_System_Int32_"></a> SetupStage\[int\]

```csharp
ICamApiSetupStage SetupStage[int Index] { get; }
```

#### Property Value

 [ICamApiSetupStage](CAMAPI.PartStage.ICamApiSetupStage.md)

### <a id="CAMAPI_PartStage_ICamApiPartAndStageList_SetupStagesCount"></a> SetupStagesCount

```csharp
int SetupStagesCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_PartStage_ICamApiPartAndStageList_GetPartStage_System_Int32_System_Int32_"></a> GetPartStage\(int, int\)

```csharp
ICamApiPartStage GetPartStage(int PartIndex, int SetupStageIndex)
```

#### Parameters

`PartIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`SetupStageIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamApiPartStage](CAMAPI.PartStage.ICamApiPartStage.md)

