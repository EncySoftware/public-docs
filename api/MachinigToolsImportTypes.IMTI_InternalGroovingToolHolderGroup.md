# <a id="MachinigToolsImportTypes_IMTI_InternalGroovingToolHolderGroup"></a> Interface IMTI\_InternalGroovingToolHolderGroup

Namespace: [MachinigToolsImportTypes](MachinigToolsImportTypes.md)  
Assembly: MachinigToolsImportTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("42A15C84-F200-4706-A6E7-07695242D9CE")]
public interface IMTI_InternalGroovingToolHolderGroup : IMTI_TurnToolItems, IMTI_MachiningToolsItem
```

#### Implements

[IMTI\_TurnToolItems](MachinigToolsImportTypes.IMTI\_TurnToolItems.md), 
[IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI\_MachiningToolsItem.md)

## Methods

### <a id="MachinigToolsImportTypes_IMTI_InternalGroovingToolHolderGroup_GetHolderType"></a> GetHolderType\(\)

```csharp
TMTI_IntGroovingToolHolderTypes GetHolderType()
```

#### Returns

 [TMTI\_IntGroovingToolHolderTypes](MachinigToolsImportTypes.TMTI\_IntGroovingToolHolderTypes.md)

### <a id="MachinigToolsImportTypes_IMTI_InternalGroovingToolHolderGroup_GetInsertType"></a> GetInsertType\(\)

```csharp
TMTI_GroovingInsertTypes GetInsertType()
```

#### Returns

 [TMTI\_GroovingInsertTypes](MachinigToolsImportTypes.TMTI\_GroovingInsertTypes.md)

### <a id="MachinigToolsImportTypes_IMTI_InternalGroovingToolHolderGroup_SetHolderAndInsertType_MachinigToolsImportTypes_TMTI_IntGroovingToolHolderTypes_MachinigToolsImportTypes_TMTI_GroovingInsertTypes_"></a> SetHolderAndInsertType\(TMTI\_IntGroovingToolHolderTypes, TMTI\_GroovingInsertTypes\)

```csharp
bool SetHolderAndInsertType(TMTI_IntGroovingToolHolderTypes HolderType, TMTI_GroovingInsertTypes InsertType)
```

#### Parameters

`HolderType` [TMTI\_IntGroovingToolHolderTypes](MachinigToolsImportTypes.TMTI\_IntGroovingToolHolderTypes.md)

`InsertType` [TMTI\_GroovingInsertTypes](MachinigToolsImportTypes.TMTI\_GroovingInsertTypes.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

