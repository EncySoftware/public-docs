# <a id="CAMAPI_Extension_PLM_IExtensionPLM"></a> Interface IExtensionPLM

Namespace: [CAMAPI.Extension.PLM](CAMAPI.Extension.PLM.md)  
Assembly: CAMAPI.Extension.PLM.dll  

```csharp
[Guid("3A1AEDE4-9462-432B-8A84-C6D49D778EBA")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IExtensionPLM : IPLMInterface
```

#### Implements

[IPLMInterface](CAMAPI.Extension.PLM.IPLMInterface.md)

## Properties

### <a id="CAMAPI_Extension_PLM_IExtensionPLM_SupportDomainAuth"></a> SupportDomainAuth

```csharp
bool SupportDomainAuth { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Extension_PLM_IExtensionPLM_SupportMachineLoad"></a> SupportMachineLoad

```csharp
bool SupportMachineLoad { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Extension_PLM_IExtensionPLM_SupportModelLoad"></a> SupportModelLoad

```csharp
bool SupportModelLoad { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Extension_PLM_IExtensionPLM_SupportPostprocessorInsideMachineLoad"></a> SupportPostprocessorInsideMachineLoad

```csharp
bool SupportPostprocessorInsideMachineLoad { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Extension_PLM_IExtensionPLM_SupportPostprocessorLoad"></a> SupportPostprocessorLoad

```csharp
bool SupportPostprocessorLoad { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Extension_PLM_IExtensionPLM_SupportProjectLoad"></a> SupportProjectLoad

```csharp
bool SupportProjectLoad { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Extension_PLM_IExtensionPLM_SupportToolLoad"></a> SupportToolLoad

```csharp
bool SupportToolLoad { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Extension_PLM_IExtensionPLM_SupportToolSave"></a> SupportToolSave

```csharp
bool SupportToolSave { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMAPI_Extension_PLM_IExtensionPLM_Connect_CAMAPI_Extension_PLM_IPLMParameterValues_System_Guid_System_Boolean_"></a> Connect\(IPLMParameterValues, Guid, bool\)

```csharp
IPLMResult Connect(IPLMParameterValues Values, Guid ConnectionId, bool UseDomainAuth)
```

#### Parameters

`Values` [IPLMParameterValues](CAMAPI.Extension.PLM.IPLMParameterValues.md)

`ConnectionId` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`UseDomainAuth` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [IPLMResult](CAMAPI.Extension.PLM.IPLMResult.md)

### <a id="CAMAPI_Extension_PLM_IExtensionPLM_Disconnect"></a> Disconnect\(\)

```csharp
IPLMResult Disconnect()
```

#### Returns

 [IPLMResult](CAMAPI.Extension.PLM.IPLMResult.md)

### <a id="CAMAPI_Extension_PLM_IExtensionPLM_DownloadItems_CAMAPI_Extension_PLM_IPLMItems_System_String_CAMAPI_Extension_PLM_IPLMDataItems__"></a> DownloadItems\(IPLMItems, string, out IPLMDataItems\)

```csharp
IPLMResult DownloadItems(IPLMItems Items, string FilePath, out IPLMDataItems DwnItems)
```

#### Parameters

`Items` [IPLMItems](CAMAPI.Extension.PLM.IPLMItems.md)

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DwnItems` [IPLMDataItems](CAMAPI.Extension.PLM.IPLMDataItems.md)

#### Returns

 [IPLMResult](CAMAPI.Extension.PLM.IPLMResult.md)

### <a id="CAMAPI_Extension_PLM_IExtensionPLM_DownloadProject_System_String_System_String_CAMAPI_Extension_PLM_IPLMDataItems__CAMAPI_Extension_PLM_IPLMProjectStructItems__"></a> DownloadProject\(string, string, out IPLMDataItems, out IPLMProjectStructItems\)

```csharp
IPLMResult DownloadProject(string ItemId, string FilePath, out IPLMDataItems DwnItems, out IPLMProjectStructItems PrjStructItems)
```

#### Parameters

`ItemId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DwnItems` [IPLMDataItems](CAMAPI.Extension.PLM.IPLMDataItems.md)

`PrjStructItems` [IPLMProjectStructItems](CAMAPI.Extension.PLM.IPLMProjectStructItems.md)

#### Returns

 [IPLMResult](CAMAPI.Extension.PLM.IPLMResult.md)

### <a id="CAMAPI_Extension_PLM_IExtensionPLM_FindItems_CAMAPI_Extension_PLM_TPLMItemType_System_String_CAMAPI_Extension_PLM_IPLMTree__"></a> FindItems\(TPLMItemType, string, out IPLMTree\)

```csharp
IPLMResult FindItems(TPLMItemType ItemType, string ItemName, out IPLMTree Items)
```

#### Parameters

`ItemType` [TPLMItemType](CAMAPI.Extension.PLM.TPLMItemType.md)

`ItemName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Items` [IPLMTree](CAMAPI.Extension.PLM.IPLMTree.md)

#### Returns

 [IPLMResult](CAMAPI.Extension.PLM.IPLMResult.md)

### <a id="CAMAPI_Extension_PLM_IExtensionPLM_GetChilds_CAMAPI_Extension_PLM_TPLMItemType_System_String_CAMAPI_Extension_PLM_IPLMTree__"></a> GetChilds\(TPLMItemType, string, out IPLMTree\)

```csharp
IPLMResult GetChilds(TPLMItemType ItemType, string ParentItemId, out IPLMTree Items)
```

#### Parameters

`ItemType` [TPLMItemType](CAMAPI.Extension.PLM.TPLMItemType.md)

`ParentItemId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Items` [IPLMTree](CAMAPI.Extension.PLM.IPLMTree.md)

#### Returns

 [IPLMResult](CAMAPI.Extension.PLM.IPLMResult.md)

### <a id="CAMAPI_Extension_PLM_IExtensionPLM_GetItem_CAMAPI_Extension_PLM_TPLMItemType_System_String_CAMAPI_Extension_PLM_IPLMTree__"></a> GetItem\(TPLMItemType, string, out IPLMTree\)

```csharp
IPLMResult GetItem(TPLMItemType ItemType, string ItemId, out IPLMTree Items)
```

#### Parameters

`ItemType` [TPLMItemType](CAMAPI.Extension.PLM.TPLMItemType.md)

`ItemId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Items` [IPLMTree](CAMAPI.Extension.PLM.IPLMTree.md)

#### Returns

 [IPLMResult](CAMAPI.Extension.PLM.IPLMResult.md)

### <a id="CAMAPI_Extension_PLM_IExtensionPLM_GetItemData_CAMAPI_Extension_PLM_TPLMItemType_System_String_CAMAPI_Extension_PLM_IPLMDataItem__"></a> GetItemData\(TPLMItemType, string, out IPLMDataItem\)

```csharp
IPLMResult GetItemData(TPLMItemType ItemType, string ItemId, out IPLMDataItem ItemData)
```

#### Parameters

`ItemType` [TPLMItemType](CAMAPI.Extension.PLM.TPLMItemType.md)

`ItemId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ItemData` [IPLMDataItem](CAMAPI.Extension.PLM.IPLMDataItem.md)

#### Returns

 [IPLMResult](CAMAPI.Extension.PLM.IPLMResult.md)

### <a id="CAMAPI_Extension_PLM_IExtensionPLM_GetLinkedItem_CAMAPI_Extension_PLM_TPLMItemType_CAMAPI_Extension_PLM_TPLMItemType_System_String_CAMAPI_Extension_PLM_IPLMTree__"></a> GetLinkedItem\(TPLMItemType, TPLMItemType, string, out IPLMTree\)

```csharp
IPLMResult GetLinkedItem(TPLMItemType ItemType, TPLMItemType LinkedItemType, string ItemId, out IPLMTree Items)
```

#### Parameters

`ItemType` [TPLMItemType](CAMAPI.Extension.PLM.TPLMItemType.md)

`LinkedItemType` [TPLMItemType](CAMAPI.Extension.PLM.TPLMItemType.md)

`ItemId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Items` [IPLMTree](CAMAPI.Extension.PLM.IPLMTree.md)

#### Returns

 [IPLMResult](CAMAPI.Extension.PLM.IPLMResult.md)

### <a id="CAMAPI_Extension_PLM_IExtensionPLM_GetParameters"></a> GetParameters\(\)

```csharp
IPLMParameters GetParameters()
```

#### Returns

 [IPLMParameters](CAMAPI.Extension.PLM.IPLMParameters.md)

### <a id="CAMAPI_Extension_PLM_IExtensionPLM_Install"></a> Install\(\)

```csharp
IPLMResult Install()
```

#### Returns

 [IPLMResult](CAMAPI.Extension.PLM.IPLMResult.md)

### <a id="CAMAPI_Extension_PLM_IExtensionPLM_SetLanguage_System_UInt32_System_Byte_"></a> SetLanguage\(uint, byte\)

```csharp
void SetLanguage(uint LanguageID, byte CodePage)
```

#### Parameters

`LanguageID` [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

`CodePage` [byte](https://learn.microsoft.com/dotnet/api/system.byte)

### <a id="CAMAPI_Extension_PLM_IExtensionPLM_Uninstall"></a> Uninstall\(\)

```csharp
IPLMResult Uninstall()
```

#### Returns

 [IPLMResult](CAMAPI.Extension.PLM.IPLMResult.md)

### <a id="CAMAPI_Extension_PLM_IExtensionPLM_UploadItem_CAMAPI_Extension_PLM_TPLMItemType_System_String_CAMAPI_Extension_PLM_IPLMFiles_CAMAPI_Extension_PLM_IPLMItemAttributes_System_Boolean_CAMAPI_Extension_PLM_IPLMDataItems__"></a> UploadItem\(TPLMItemType, string, IPLMFiles, IPLMItemAttributes, bool, out IPLMDataItems\)

```csharp
IPLMResult UploadItem(TPLMItemType ItemType, string ItemId, IPLMFiles Files, IPLMItemAttributes ItemAttributes, bool Replace, out IPLMDataItems UplItems)
```

#### Parameters

`ItemType` [TPLMItemType](CAMAPI.Extension.PLM.TPLMItemType.md)

`ItemId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Files` [IPLMFiles](CAMAPI.Extension.PLM.IPLMFiles.md)

`ItemAttributes` [IPLMItemAttributes](CAMAPI.Extension.PLM.IPLMItemAttributes.md)

`Replace` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`UplItems` [IPLMDataItems](CAMAPI.Extension.PLM.IPLMDataItems.md)

#### Returns

 [IPLMResult](CAMAPI.Extension.PLM.IPLMResult.md)

### <a id="CAMAPI_Extension_PLM_IExtensionPLM_UploadProject_CAMAPI_Extension_PLM_IPLMCAMProject_System_Boolean_System_Boolean_"></a> UploadProject\(IPLMCAMProject, bool, bool\)

```csharp
IPLMResult UploadProject(IPLMCAMProject Project, bool SaveAs, bool Replace)
```

#### Parameters

`Project` [IPLMCAMProject](CAMAPI.Extension.PLM.IPLMCAMProject.md)

`SaveAs` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Replace` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [IPLMResult](CAMAPI.Extension.PLM.IPLMResult.md)

