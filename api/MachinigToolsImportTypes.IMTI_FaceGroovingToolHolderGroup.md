# <a id="MachinigToolsImportTypes_IMTI_FaceGroovingToolHolderGroup"></a> Interface IMTI\_FaceGroovingToolHolderGroup

Namespace: [MachinigToolsImportTypes](MachinigToolsImportTypes.md)  
Assembly: MachinigToolsImportTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("C8884650-68B2-43E8-877C-34D4F5A0923D")]
public interface IMTI_FaceGroovingToolHolderGroup : IMTI_TurnToolItems, IMTI_MachiningToolsItem
```

#### Implements

[IMTI\_TurnToolItems](MachinigToolsImportTypes.IMTI\_TurnToolItems.md), 
[IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI\_MachiningToolsItem.md)

## Methods

### <a id="MachinigToolsImportTypes_IMTI_FaceGroovingToolHolderGroup_GetHolderType"></a> GetHolderType\(\)

```csharp
TMTI_FaceGroovingToolHolderTypes GetHolderType()
```

#### Returns

 [TMTI\_FaceGroovingToolHolderTypes](MachinigToolsImportTypes.TMTI\_FaceGroovingToolHolderTypes.md)

### <a id="MachinigToolsImportTypes_IMTI_FaceGroovingToolHolderGroup_GetInsertType"></a> GetInsertType\(\)

```csharp
TMTI_GroovingInsertTypes GetInsertType()
```

#### Returns

 [TMTI\_GroovingInsertTypes](MachinigToolsImportTypes.TMTI\_GroovingInsertTypes.md)

### <a id="MachinigToolsImportTypes_IMTI_FaceGroovingToolHolderGroup_SetHolderAndInsertType_MachinigToolsImportTypes_TMTI_FaceGroovingToolHolderTypes_MachinigToolsImportTypes_TMTI_GroovingInsertTypes_"></a> SetHolderAndInsertType\(TMTI\_FaceGroovingToolHolderTypes, TMTI\_GroovingInsertTypes\)

```csharp
bool SetHolderAndInsertType(TMTI_FaceGroovingToolHolderTypes HolderType, TMTI_GroovingInsertTypes InsertType)
```

#### Parameters

`HolderType` [TMTI\_FaceGroovingToolHolderTypes](MachinigToolsImportTypes.TMTI\_FaceGroovingToolHolderTypes.md)

`InsertType` [TMTI\_GroovingInsertTypes](MachinigToolsImportTypes.TMTI\_GroovingInsertTypes.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

