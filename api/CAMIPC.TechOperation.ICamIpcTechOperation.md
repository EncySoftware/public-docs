# <a id="CAMIPC_TechOperation_ICamIpcTechOperation"></a> Interface ICamIpcTechOperation

Namespace: [CAMIPC.TechOperation](CAMIPC.TechOperation.md)  
Assembly: CAMIPC.TechOperation.dll  

```csharp
[Guid("00AC86E7-3B17-4078-9743-75E3F1C52CC1")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcTechOperation
```

## Properties

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_ApproachRule"></a> ApproachRule

```csharp
string ApproachRule { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_Machine"></a> Machine

```csharp
ICamIpcMachine Machine { get; }
```

#### Property Value

 [ICamIpcMachine](CAMIPC.Machine.ICamIpcMachine.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_MachineConfiguration"></a> MachineConfiguration

```csharp
ICamIpcMachineConfiguration MachineConfiguration { get; }
```

#### Property Value

 [ICamIpcMachineConfiguration](CAMIPC.MachineConfiguration.ICamIpcMachineConfiguration.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_McdTree"></a> McdTree

```csharp
ICamIpcMcdTree McdTree { get; }
```

#### Property Value

 [ICamIpcMcdTree](CAMIPC.TechOperation.ICamIpcMcdTree.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_ModelFormerFixtures"></a> ModelFormerFixtures

```csharp
ICamIpcModelFormer ModelFormerFixtures { get; }
```

#### Property Value

 [ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_ModelFormerHoles"></a> ModelFormerHoles

```csharp
ICamIpcModelFormer ModelFormerHoles { get; }
```

#### Property Value

 [ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_ModelFormerJobAssignment"></a> ModelFormerJobAssignment

```csharp
ICamIpcModelFormer ModelFormerJobAssignment { get; }
```

#### Property Value

 [ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_ModelFormerPart"></a> ModelFormerPart

```csharp
ICamIpcModelFormer ModelFormerPart { get; }
```

#### Property Value

 [ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_ModelFormerRestrictions"></a> ModelFormerRestrictions

```csharp
ICamIpcModelFormer ModelFormerRestrictions { get; }
```

#### Property Value

 [ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_ModelFormerWorkpiece"></a> ModelFormerWorkpiece

```csharp
ICamIpcModelFormer ModelFormerWorkpiece { get; }
```

#### Property Value

 [ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_RecoveryMcdTree"></a> RecoveryMcdTree

```csharp
ICamIpcMcdTree RecoveryMcdTree { get; }
```

#### Property Value

 [ICamIpcMcdTree](CAMIPC.TechOperation.ICamIpcMcdTree.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_ReturnRule"></a> ReturnRule

```csharp
string ReturnRule { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_UserParameters"></a> UserParameters

```csharp
ICamIpcUserParametersList UserParameters { get; }
```

#### Property Value

 [ICamIpcUserParametersList](CAMIPC.TechOperation.ICamIpcUserParametersList.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_WorkpieceCoordinateSystem"></a> WorkpieceCoordinateSystem

```csharp
ICamIpcWorkpieceCoordinateSystem WorkpieceCoordinateSystem { get; }
```

#### Property Value

 [ICamIpcWorkpieceCoordinateSystem](CAMIPC.Workpiece.ICamIpcWorkpieceCoordinateSystem.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_XMLProp"></a> XMLProp

```csharp
ICamIpcXmlPropPointer XMLProp { get; }
```

#### Property Value

 [ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)

## Methods

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_ApplyApproachRuleAsCustom_CAMIPC_ExecuteContext_TExecuteContext__"></a> ApplyApproachRuleAsCustom\(ref TExecuteContext\)

```csharp
void ApplyApproachRuleAsCustom(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_ApplyReturnRuleAsCustom_CAMIPC_ExecuteContext_TExecuteContext__"></a> ApplyReturnRuleAsCustom\(ref TExecuteContext\)

```csharp
void ApplyReturnRuleAsCustom(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetApproachIsCustom_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetApproachIsCustom\(ref TExecuteContext\)

```csharp
bool GetApproachIsCustom(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetApproachRule_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetApproachRule\(ref TExecuteContext\)

```csharp
ICamIpcApproachReturnRule GetApproachRule(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcApproachReturnRule](CAMIPC.TechOperation.ICamIpcApproachReturnRule.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetBlocksStatistics_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetBlocksStatistics\(ref TExecuteContext\)

```csharp
TCamApiTechOperationBlocksStatistics GetBlocksStatistics(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TCamApiTechOperationBlocksStatistics](CAMAPI.TechOperation.TCamApiTechOperationBlocksStatistics.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetCalculated_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCalculated\(ref TExecuteContext\)

```csharp
bool GetCalculated(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetChannelIndex_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetChannelIndex\(ref TExecuteContext\)

```csharp
int GetChannelIndex(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetEnabled_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetEnabled\(ref TExecuteContext\)

```csharp
bool GetEnabled(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetId\(ref TExecuteContext\)

```csharp
string GetId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetIsCollisionError_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsCollisionError\(ref TExecuteContext\)

```csharp
bool GetIsCollisionError(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetIsCompensationError_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsCompensationError\(ref TExecuteContext\)

```csharp
bool GetIsCompensationError(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetIsError_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsError\(ref TExecuteContext\)

```csharp
bool GetIsError(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetIsGougeError_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsGougeError\(ref TExecuteContext\)

```csharp
bool GetIsGougeError(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetIsHolderError_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsHolderError\(ref TExecuteContext\)

```csharp
bool GetIsHolderError(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetIsMachiningResultCalculated_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsMachiningResultCalculated\(ref TExecuteContext\)

```csharp
bool GetIsMachiningResultCalculated(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetIsPlungeError_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsPlungeError\(ref TExecuteContext\)

```csharp
bool GetIsPlungeError(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetIsRapidError_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsRapidError\(ref TExecuteContext\)

```csharp
bool GetIsRapidError(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetIsToolOverloadError_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsToolOverloadError\(ref TExecuteContext\)

```csharp
bool GetIsToolOverloadError(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetIsTravelError_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsTravelError\(ref TExecuteContext\)

```csharp
bool GetIsTravelError(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetIsTurnDirectionError_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsTurnDirectionError\(ref TExecuteContext\)

```csharp
bool GetIsTurnDirectionError(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetLengthStatistics_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetLengthStatistics\(ref TExecuteContext\)

```csharp
TCamApiTechOperationLengthStatistics GetLengthStatistics(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TCamApiTechOperationLengthStatistics](CAMAPI.TechOperation.TCamApiTechOperationLengthStatistics.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetName_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetName\(ref TExecuteContext\)

```csharp
string GetName(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetNeedDeleteChips_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetNeedDeleteChips\(ref TExecuteContext\)

```csharp
bool GetNeedDeleteChips(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetRedundantAxesOptimizer_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetRedundantAxesOptimizer\(ref TExecuteContext\)

```csharp
ICamIpcRedundantAxesOptimizer GetRedundantAxesOptimizer(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetReturnIsCustom_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetReturnIsCustom\(ref TExecuteContext\)

```csharp
bool GetReturnIsCustom(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetReturnRule_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetReturnRule\(ref TExecuteContext\)

```csharp
ICamIpcApproachReturnRule GetReturnRule(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcApproachReturnRule](CAMIPC.TechOperation.ICamIpcApproachReturnRule.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetSimulated_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSimulated\(ref TExecuteContext\)

```csharp
bool GetSimulated(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetTimeStatistics_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetTimeStatistics\(ref TExecuteContext\)

```csharp
TCamApiTechOperationTimeStatistics GetTimeStatistics(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TCamApiTechOperationTimeStatistics](CAMAPI.TechOperation.TCamApiTechOperationTimeStatistics.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_GetVolumeStatistics_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetVolumeStatistics\(ref TExecuteContext\)

```csharp
TCamApiTechOperationVolumeStatistics GetVolumeStatistics(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TCamApiTechOperationVolumeStatistics](CAMAPI.TechOperation.TCamApiTechOperationVolumeStatistics.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_InitMachineEvaluator_CAMIPC_Machine_ICamIpcMachineEvaluator_CAMIPC_ExecuteContext_TExecuteContext__"></a> InitMachineEvaluator\(ICamIpcMachineEvaluator, ref TExecuteContext\)

```csharp
void InitMachineEvaluator(ICamIpcMachineEvaluator MachineEvaluator, ref TExecuteContext ExecuteContext)
```

#### Parameters

`MachineEvaluator` [ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_LoadFromXmlProp_CAMIPC_XmlProp_ICamIpcXmlPropPointer_CAMIPC_ExecuteContext_TExecuteContext__"></a> LoadFromXmlProp\(ICamIpcXmlPropPointer, ref TExecuteContext\)

```csharp
void LoadFromXmlProp(ICamIpcXmlPropPointer XMLProp, ref TExecuteContext ExecuteContext)
```

#### Parameters

`XMLProp` [ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_SaveToXmlProp_CAMIPC_ExecuteContext_TExecuteContext__"></a> SaveToXmlProp\(ref TExecuteContext\)

```csharp
ICamIpcXmlPropPointer SaveToXmlProp(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperation_SetName_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetName\(string, ref TExecuteContext\)

```csharp
void SetName(string Name, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

