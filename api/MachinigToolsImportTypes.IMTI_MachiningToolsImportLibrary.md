# <a id="MachinigToolsImportTypes_IMTI_MachiningToolsImportLibrary"></a> Interface IMTI\_MachiningToolsImportLibrary

Namespace: [MachinigToolsImportTypes](MachinigToolsImportTypes.md)  
Assembly: MachinigToolsImportTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("27B177AA-2C7E-493D-A176-8F57810ADCA1")]
public interface IMTI_MachiningToolsImportLibrary
```

## Methods

### <a id="MachinigToolsImportTypes_IMTI_MachiningToolsImportLibrary_CreateNewToolItem_System_String_"></a> CreateNewToolItem\(string\)

```csharp
IMTI_MachiningToolsItem CreateNewToolItem(string ItemClassName)
```

#### Parameters

`ItemClassName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI\_MachiningToolsItem.md)

### <a id="MachinigToolsImportTypes_IMTI_MachiningToolsImportLibrary_CreateNewToolsStorage_System_String_"></a> CreateNewToolsStorage\(string\)

```csharp
IMTI_MachiningToolsStorage CreateNewToolsStorage(string StorageFileName)
```

#### Parameters

`StorageFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IMTI\_MachiningToolsStorage](MachinigToolsImportTypes.IMTI\_MachiningToolsStorage.md)

### <a id="MachinigToolsImportTypes_IMTI_MachiningToolsImportLibrary_OpenExistingToolsStorage_System_String_"></a> OpenExistingToolsStorage\(string\)

```csharp
IMTI_MachiningToolsStorage OpenExistingToolsStorage(string StorageFileName)
```

#### Parameters

`StorageFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IMTI\_MachiningToolsStorage](MachinigToolsImportTypes.IMTI\_MachiningToolsStorage.md)

### <a id="MachinigToolsImportTypes_IMTI_MachiningToolsImportLibrary_SaveToolItemToFile_MachinigToolsImportTypes_IMTI_MachiningToolsItem_System_String_System_String__"></a> SaveToolItemToFile\(IMTI\_MachiningToolsItem, string, out string\)

```csharp
bool SaveToolItemToFile(IMTI_MachiningToolsItem item, string FileName, out string ErrorMessage)
```

#### Parameters

`item` [IMTI\_MachiningToolsItem](MachinigToolsImportTypes.IMTI\_MachiningToolsItem.md)

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ErrorMessage` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

