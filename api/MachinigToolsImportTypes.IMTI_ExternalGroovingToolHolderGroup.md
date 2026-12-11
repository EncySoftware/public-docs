# <a id="MachinigToolsImportTypes_IMTI_ExternalGroovingToolHolderGroup"></a> Interface IMTI\_ExternalGroovingToolHolderGroup

Namespace: [MachinigToolsImportTypes](MachinigToolsImportTypes.md)  
Assembly: MachinigToolsImportTypes.dll  

```csharp
[Guid("10C63EA3-393B-46D2-B4F4-554249F61DFF")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IMTI_ExternalGroovingToolHolderGroup : IMTI_TurnToolItems, IMTI_MachiningToolsItem
```

#### Implements

[IMTI\_TurnToolItems](MachinigToolsImportTypes.IMTI\_TurnToolItems.md), 
[IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI\_MachiningToolsItem.md)

## Methods

### <a id="MachinigToolsImportTypes_IMTI_ExternalGroovingToolHolderGroup_GetHolderType"></a> GetHolderType\(\)

```csharp
TMTI_ExtGroovingToolHolderTypes GetHolderType()
```

#### Returns

 [TMTI\_ExtGroovingToolHolderTypes](MachinigToolsImportTypes.TMTI\_ExtGroovingToolHolderTypes.md)

### <a id="MachinigToolsImportTypes_IMTI_ExternalGroovingToolHolderGroup_GetInsertType"></a> GetInsertType\(\)

```csharp
TMTI_GroovingInsertTypes GetInsertType()
```

#### Returns

 [TMTI\_GroovingInsertTypes](MachinigToolsImportTypes.TMTI\_GroovingInsertTypes.md)

### <a id="MachinigToolsImportTypes_IMTI_ExternalGroovingToolHolderGroup_SetHolderAndInsertType_MachinigToolsImportTypes_TMTI_ExtGroovingToolHolderTypes_MachinigToolsImportTypes_TMTI_GroovingInsertTypes_"></a> SetHolderAndInsertType\(TMTI\_ExtGroovingToolHolderTypes, TMTI\_GroovingInsertTypes\)

```csharp
bool SetHolderAndInsertType(TMTI_ExtGroovingToolHolderTypes HolderType, TMTI_GroovingInsertTypes InsertType)
```

#### Parameters

`HolderType` [TMTI\_ExtGroovingToolHolderTypes](MachinigToolsImportTypes.TMTI\_ExtGroovingToolHolderTypes.md)

`InsertType` [TMTI\_GroovingInsertTypes](MachinigToolsImportTypes.TMTI\_GroovingInsertTypes.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

