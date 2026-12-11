# <a id="MachinigToolsImportTypes_IMTI_InternalThreadingToolHolderGroup"></a> Interface IMTI\_InternalThreadingToolHolderGroup

Namespace: [MachinigToolsImportTypes](MachinigToolsImportTypes.md)  
Assembly: MachinigToolsImportTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("0662E800-E2C6-4DB8-BE9C-E9C06C4A38B1")]
public interface IMTI_InternalThreadingToolHolderGroup : IMTI_TurnToolItems, IMTI_MachiningToolsItem
```

#### Implements

[IMTI\_TurnToolItems](MachinigToolsImportTypes.IMTI\_TurnToolItems.md), 
[IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI\_MachiningToolsItem.md)

## Methods

### <a id="MachinigToolsImportTypes_IMTI_InternalThreadingToolHolderGroup_GetHolderType"></a> GetHolderType\(\)

```csharp
TMTI_ThreadingToolHolderTypes GetHolderType()
```

#### Returns

 [TMTI\_ThreadingToolHolderTypes](MachinigToolsImportTypes.TMTI\_ThreadingToolHolderTypes.md)

### <a id="MachinigToolsImportTypes_IMTI_InternalThreadingToolHolderGroup_GetInsertType"></a> GetInsertType\(\)

```csharp
TMTI_ThreadingInsertTypes GetInsertType()
```

#### Returns

 [TMTI\_ThreadingInsertTypes](MachinigToolsImportTypes.TMTI\_ThreadingInsertTypes.md)

### <a id="MachinigToolsImportTypes_IMTI_InternalThreadingToolHolderGroup_SetHolderAndInsertType_MachinigToolsImportTypes_TMTI_ThreadingToolHolderTypes_MachinigToolsImportTypes_TMTI_ThreadingInsertTypes_"></a> SetHolderAndInsertType\(TMTI\_ThreadingToolHolderTypes, TMTI\_ThreadingInsertTypes\)

```csharp
bool SetHolderAndInsertType(TMTI_ThreadingToolHolderTypes HolderType, TMTI_ThreadingInsertTypes InsertType)
```

#### Parameters

`HolderType` [TMTI\_ThreadingToolHolderTypes](MachinigToolsImportTypes.TMTI\_ThreadingToolHolderTypes.md)

`InsertType` [TMTI\_ThreadingInsertTypes](MachinigToolsImportTypes.TMTI\_ThreadingInsertTypes.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

