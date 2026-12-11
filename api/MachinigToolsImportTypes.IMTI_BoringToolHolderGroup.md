# <a id="MachinigToolsImportTypes_IMTI_BoringToolHolderGroup"></a> Interface IMTI\_BoringToolHolderGroup

Namespace: [MachinigToolsImportTypes](MachinigToolsImportTypes.md)  
Assembly: MachinigToolsImportTypes.dll  

```csharp
[Guid("CA2B1511-6313-475D-988D-9244155B052F")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IMTI_BoringToolHolderGroup : IMTI_TurnToolItems, IMTI_MachiningToolsItem
```

#### Implements

[IMTI\_TurnToolItems](MachinigToolsImportTypes.IMTI\_TurnToolItems.md), 
[IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI\_MachiningToolsItem.md)

## Methods

### <a id="MachinigToolsImportTypes_IMTI_BoringToolHolderGroup_GetHolderType"></a> GetHolderType\(\)

```csharp
TMTI_BoringlToolHolderTypes GetHolderType()
```

#### Returns

 [TMTI\_BoringlToolHolderTypes](MachinigToolsImportTypes.TMTI\_BoringlToolHolderTypes.md)

### <a id="MachinigToolsImportTypes_IMTI_BoringToolHolderGroup_GetInsertType"></a> GetInsertType\(\)

```csharp
TMTI_ExternalToolHolderInsertTypes GetInsertType()
```

#### Returns

 [TMTI\_ExternalToolHolderInsertTypes](MachinigToolsImportTypes.TMTI\_ExternalToolHolderInsertTypes.md)

### <a id="MachinigToolsImportTypes_IMTI_BoringToolHolderGroup_SetHolderAndInsertType_MachinigToolsImportTypes_TMTI_BoringlToolHolderTypes_MachinigToolsImportTypes_TMTI_ExternalToolHolderInsertTypes_"></a> SetHolderAndInsertType\(TMTI\_BoringlToolHolderTypes, TMTI\_ExternalToolHolderInsertTypes\)

```csharp
bool SetHolderAndInsertType(TMTI_BoringlToolHolderTypes HolderType, TMTI_ExternalToolHolderInsertTypes InsertType)
```

#### Parameters

`HolderType` [TMTI\_BoringlToolHolderTypes](MachinigToolsImportTypes.TMTI\_BoringlToolHolderTypes.md)

`InsertType` [TMTI\_ExternalToolHolderInsertTypes](MachinigToolsImportTypes.TMTI\_ExternalToolHolderInsertTypes.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

