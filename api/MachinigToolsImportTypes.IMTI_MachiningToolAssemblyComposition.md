# <a id="MachinigToolsImportTypes_IMTI_MachiningToolAssemblyComposition"></a> Interface IMTI\_MachiningToolAssemblyComposition

Namespace: [MachinigToolsImportTypes](MachinigToolsImportTypes.md)  
Assembly: MachinigToolsImportTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("3DA206B4-4163-4950-8BF2-4CF7F72533F5")]
public interface IMTI_MachiningToolAssemblyComposition
```

## Methods

### <a id="MachinigToolsImportTypes_IMTI_MachiningToolAssemblyComposition_AddItem_System_String_System_String_MachinigToolsImportTypes_TMTI_AssemblyItemType_System_String_System_String_System_String_System_String_"></a> AddItem\(string, string, TMTI\_AssemblyItemType, string, string, string, string\)

```csharp
void AddItem(string NodeID, string ParentNodeID, TMTI_AssemblyItemType ItemType, string ItemName, string ItemCode, string ClassCode, string SourceID)
```

#### Parameters

`NodeID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ParentNodeID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ItemType` [TMTI\_AssemblyItemType](MachinigToolsImportTypes.TMTI\_AssemblyItemType.md)

`ItemName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ItemCode` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ClassCode` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SourceID` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="MachinigToolsImportTypes_IMTI_MachiningToolAssemblyComposition_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="MachinigToolsImportTypes_IMTI_MachiningToolAssemblyComposition_SetAssemblyInfo_System_String_System_String_System_String_System_String_"></a> SetAssemblyInfo\(string, string, string, string\)

```csharp
void SetAssemblyInfo(string SourceSystem, string AssemblyName, string AssemblyCode, string AssemblyID)
```

#### Parameters

`SourceSystem` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AssemblyName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AssemblyCode` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AssemblyID` [string](https://learn.microsoft.com/dotnet/api/system.string)

