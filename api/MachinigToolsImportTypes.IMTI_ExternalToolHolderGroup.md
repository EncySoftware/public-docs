# <a id="MachinigToolsImportTypes_IMTI_ExternalToolHolderGroup"></a> Interface IMTI\_ExternalToolHolderGroup

Namespace: [MachinigToolsImportTypes](MachinigToolsImportTypes.md)  
Assembly: MachinigToolsImportTypes.dll  

```csharp
[Guid("B2DF7F0F-0EB8-46BD-839F-A43AB30B7240")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IMTI_ExternalToolHolderGroup : IMTI_TurnToolItems, IMTI_MachiningToolsItem
```

#### Implements

[IMTI\_TurnToolItems](MachinigToolsImportTypes.IMTI\_TurnToolItems.md), 
[IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI\_MachiningToolsItem.md)

## Methods

### <a id="MachinigToolsImportTypes_IMTI_ExternalToolHolderGroup_GetHolderType"></a> GetHolderType\(\)

```csharp
TMTI_ExternalToolHolderTypes GetHolderType()
```

#### Returns

 [TMTI\_ExternalToolHolderTypes](MachinigToolsImportTypes.TMTI\_ExternalToolHolderTypes.md)

### <a id="MachinigToolsImportTypes_IMTI_ExternalToolHolderGroup_GetInsertType"></a> GetInsertType\(\)

```csharp
TMTI_ExternalToolHolderInsertTypes GetInsertType()
```

#### Returns

 [TMTI\_ExternalToolHolderInsertTypes](MachinigToolsImportTypes.TMTI\_ExternalToolHolderInsertTypes.md)

### <a id="MachinigToolsImportTypes_IMTI_ExternalToolHolderGroup_SetHolderAndInsertType_MachinigToolsImportTypes_TMTI_ExternalToolHolderTypes_MachinigToolsImportTypes_TMTI_ExternalToolHolderInsertTypes_"></a> SetHolderAndInsertType\(TMTI\_ExternalToolHolderTypes, TMTI\_ExternalToolHolderInsertTypes\)

```csharp
bool SetHolderAndInsertType(TMTI_ExternalToolHolderTypes HolderType, TMTI_ExternalToolHolderInsertTypes InsertType)
```

#### Parameters

`HolderType` [TMTI\_ExternalToolHolderTypes](MachinigToolsImportTypes.TMTI\_ExternalToolHolderTypes.md)

`InsertType` [TMTI\_ExternalToolHolderInsertTypes](MachinigToolsImportTypes.TMTI\_ExternalToolHolderInsertTypes.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

