# <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures"></a> Interface ICamApiModelFormerWithFixtures

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("7E5FA8B9-C0D1-4234-E5F6-A7B8C9D0E1F2")]
public interface ICamApiModelFormerWithFixtures
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures_IsFromPrevSetup"></a> IsFromPrevSetup

```csharp
bool IsFromPrevSetup { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures_LibraryComponentCount"></a> LibraryComponentCount

```csharp
int LibraryComponentCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures_LibraryComponentFile_System_Int32_"></a> LibraryComponentFile\[int\]

```csharp
string LibraryComponentFile[int Index] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures_AddChuck"></a> AddChuck\(\)

```csharp
ICamApiFixtureConnectorItem AddChuck()
```

#### Returns

 [ICamApiFixtureConnectorItem](CAMAPI.ModelFormerTypes.ICamApiFixtureConnectorItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures_AddClamp"></a> AddClamp\(\)

```csharp
ICamApiFixtureConnectorItem AddClamp()
```

#### Returns

 [ICamApiFixtureConnectorItem](CAMAPI.ModelFormerTypes.ICamApiFixtureConnectorItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures_AddFacesSelected"></a> AddFacesSelected\(\)

```csharp
ICamApiListModelItem AddFacesSelected()
```

#### Returns

 [ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures_AddNode"></a> AddNode\(\)

```csharp
ICamApiFixtureNodeItem AddNode()
```

#### Returns

 [ICamApiFixtureNodeItem](CAMAPI.ModelFormerTypes.ICamApiFixtureNodeItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures_AddVise"></a> AddVise\(\)

```csharp
ICamApiFixtureConnectorItem AddVise()
```

#### Returns

 [ICamApiFixtureConnectorItem](CAMAPI.ModelFormerTypes.ICamApiFixtureConnectorItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures_DeleteAll_CAMAPI_ResultStatus_TResultStatus__"></a> DeleteAll\(out TResultStatus\)

```csharp
void DeleteAll(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures_DeleteConnector_CAMAPI_ModelFormerTypes_ICamApiFixtureConnectorItem_CAMAPI_ResultStatus_TResultStatus__"></a> DeleteConnector\(ICamApiFixtureConnectorItem, out TResultStatus\)

```csharp
void DeleteConnector(ICamApiFixtureConnectorItem Item, out TResultStatus ret)
```

#### Parameters

`Item` [ICamApiFixtureConnectorItem](CAMAPI.ModelFormerTypes.ICamApiFixtureConnectorItem.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures_DeleteItemByCaption_System_String_"></a> DeleteItemByCaption\(string\)

```csharp
bool DeleteItemByCaption(string Caption)
```

#### Parameters

`Caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures_DeleteNode_CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem_CAMAPI_ResultStatus_TResultStatus__"></a> DeleteNode\(ICamApiFixtureNodeItem, out TResultStatus\)

```csharp
void DeleteNode(ICamApiFixtureNodeItem Item, out TResultStatus ret)
```

#### Parameters

`Item` [ICamApiFixtureNodeItem](CAMAPI.ModelFormerTypes.ICamApiFixtureNodeItem.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures_DuplicateConnector_CAMAPI_ModelFormerTypes_ICamApiFixtureConnectorItem_CAMAPI_ResultStatus_TResultStatus__"></a> DuplicateConnector\(ICamApiFixtureConnectorItem, out TResultStatus\)

```csharp
ICamApiFixtureConnectorItem DuplicateConnector(ICamApiFixtureConnectorItem Item, out TResultStatus ret)
```

#### Parameters

`Item` [ICamApiFixtureConnectorItem](CAMAPI.ModelFormerTypes.ICamApiFixtureConnectorItem.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiFixtureConnectorItem](CAMAPI.ModelFormerTypes.ICamApiFixtureConnectorItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures_FindConnector_System_String_"></a> FindConnector\(string\)

```csharp
ICamApiFixtureConnectorItem FindConnector(string Caption)
```

#### Parameters

`Caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiFixtureConnectorItem](CAMAPI.ModelFormerTypes.ICamApiFixtureConnectorItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures_FindConnectorAt_System_String_System_Int32_"></a> FindConnectorAt\(string, int\)

```csharp
ICamApiFixtureConnectorItem FindConnectorAt(string Caption, int Occurrence)
```

#### Parameters

`Caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Occurrence` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamApiFixtureConnectorItem](CAMAPI.ModelFormerTypes.ICamApiFixtureConnectorItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures_ImportComponentFromFile_System_String_"></a> ImportComponentFromFile\(string\)

```csharp
ICamApiFixtureConnectorItem ImportComponentFromFile(string FileName)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiFixtureConnectorItem](CAMAPI.ModelFormerTypes.ICamApiFixtureConnectorItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures_SaveComponentToLibrary_CAMAPI_ModelFormerTypes_ICamApiFixtureConnectorItem_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SaveComponentToLibrary\(ICamApiFixtureConnectorItem, string, out TResultStatus\)

```csharp
string SaveComponentToLibrary(ICamApiFixtureConnectorItem Item, string Name, out TResultStatus ret)
```

#### Parameters

`Item` [ICamApiFixtureConnectorItem](CAMAPI.ModelFormerTypes.ICamApiFixtureConnectorItem.md)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

