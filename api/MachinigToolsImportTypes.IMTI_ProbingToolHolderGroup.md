# <a id="MachinigToolsImportTypes_IMTI_ProbingToolHolderGroup"></a> Interface IMTI\_ProbingToolHolderGroup

Namespace: [MachinigToolsImportTypes](MachinigToolsImportTypes.md)  
Assembly: MachinigToolsImportTypes.dll  

```csharp
[Guid("9A3013F5-A2E5-47DB-B215-BF1B2ABA109C")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IMTI_ProbingToolHolderGroup : IMTI_TurnToolItems, IMTI_MachiningToolsItem
```

#### Implements

[IMTI\_TurnToolItems](MachinigToolsImportTypes.IMTI\_TurnToolItems.md), 
[IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI\_MachiningToolsItem.md)

## Methods

### <a id="MachinigToolsImportTypes_IMTI_ProbingToolHolderGroup_GetHolderType"></a> GetHolderType\(\)

```csharp
TMTI_ProbingToolHolderTypes GetHolderType()
```

#### Returns

 [TMTI\_ProbingToolHolderTypes](MachinigToolsImportTypes.TMTI\_ProbingToolHolderTypes.md)

### <a id="MachinigToolsImportTypes_IMTI_ProbingToolHolderGroup_GetInsertType"></a> GetInsertType\(\)

```csharp
TMTI_ProbingInsertTypes GetInsertType()
```

#### Returns

 [TMTI\_ProbingInsertTypes](MachinigToolsImportTypes.TMTI\_ProbingInsertTypes.md)

### <a id="MachinigToolsImportTypes_IMTI_ProbingToolHolderGroup_SetHolderAndInsertType_MachinigToolsImportTypes_TMTI_ProbingToolHolderTypes_MachinigToolsImportTypes_TMTI_ProbingInsertTypes_"></a> SetHolderAndInsertType\(TMTI\_ProbingToolHolderTypes, TMTI\_ProbingInsertTypes\)

```csharp
bool SetHolderAndInsertType(TMTI_ProbingToolHolderTypes HolderType, TMTI_ProbingInsertTypes InsertType)
```

#### Parameters

`HolderType` [TMTI\_ProbingToolHolderTypes](MachinigToolsImportTypes.TMTI\_ProbingToolHolderTypes.md)

`InsertType` [TMTI\_ProbingInsertTypes](MachinigToolsImportTypes.TMTI\_ProbingInsertTypes.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

