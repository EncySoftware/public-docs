# <a id="CAMAPI_DotnetHelper_ModelFormerWithFixturesHelper"></a> Class ModelFormerWithFixturesHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerWithFixtures](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithFixtures.md)

```csharp
public static class ModelFormerWithFixturesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithFixturesHelper](CAMAPI.DotnetHelper.ModelFormerWithFixturesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerWithFixturesHelper_AddChuck_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures__"></a> AddChuck\(ComWrapper<ICamApiModelFormerWithFixtures\>\)

```csharp
public static ComWrapper<ICamApiFixtureConnectorItem> AddChuck(this ComWrapper<ICamApiModelFormerWithFixtures> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithFixtures](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithFixtures.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFixtureConnectorItem](CAMAPI.ModelFormerTypes.ICamApiFixtureConnectorItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithFixturesHelper_AddClamp_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures__"></a> AddClamp\(ComWrapper<ICamApiModelFormerWithFixtures\>\)

```csharp
public static ComWrapper<ICamApiFixtureConnectorItem> AddClamp(this ComWrapper<ICamApiModelFormerWithFixtures> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithFixtures](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithFixtures.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFixtureConnectorItem](CAMAPI.ModelFormerTypes.ICamApiFixtureConnectorItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithFixturesHelper_AddFacesSelected_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures__"></a> AddFacesSelected\(ComWrapper<ICamApiModelFormerWithFixtures\>\)

```csharp
public static ComWrapper<ICamApiListModelItem> AddFacesSelected(this ComWrapper<ICamApiModelFormerWithFixtures> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithFixtures](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithFixtures.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithFixturesHelper_AddNode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures__"></a> AddNode\(ComWrapper<ICamApiModelFormerWithFixtures\>\)

```csharp
public static ComWrapper<ICamApiFixtureNodeItem> AddNode(this ComWrapper<ICamApiModelFormerWithFixtures> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithFixtures](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithFixtures.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFixtureNodeItem](CAMAPI.ModelFormerTypes.ICamApiFixtureNodeItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithFixturesHelper_AddVise_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures__"></a> AddVise\(ComWrapper<ICamApiModelFormerWithFixtures\>\)

```csharp
public static ComWrapper<ICamApiFixtureConnectorItem> AddVise(this ComWrapper<ICamApiModelFormerWithFixtures> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithFixtures](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithFixtures.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFixtureConnectorItem](CAMAPI.ModelFormerTypes.ICamApiFixtureConnectorItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithFixturesHelper_AsWithFixtures_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> AsWithFixtures\(ComWrapper<ICamApiModelFormer\>\)

QueryInterface on a generic [ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md). Check <code>.IsNull</code>
if the former does not support fixtures.

```csharp
public static ComWrapper<ICamApiModelFormerWithFixtures> AsWithFixtures(this ComWrapper<ICamApiModelFormer> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithFixtures](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithFixtures.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithFixturesHelper_DeleteAll_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures__"></a> DeleteAll\(ComWrapper<ICamApiModelFormerWithFixtures\>\)

```csharp
public static void DeleteAll(this ComWrapper<ICamApiModelFormerWithFixtures> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithFixtures](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithFixtures.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithFixturesHelper_DeleteConnector_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFixtureConnectorItem__"></a> DeleteConnector\(ComWrapper<ICamApiModelFormerWithFixtures\>, ComWrapper<ICamApiFixtureConnectorItem\>\)

```csharp
public static void DeleteConnector(this ComWrapper<ICamApiModelFormerWithFixtures> com, ComWrapper<ICamApiFixtureConnectorItem> item)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithFixtures](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithFixtures.md)\>

`item` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFixtureConnectorItem](CAMAPI.ModelFormerTypes.ICamApiFixtureConnectorItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithFixturesHelper_DeleteItemByCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures__System_String_"></a> DeleteItemByCaption\(ComWrapper<ICamApiModelFormerWithFixtures\>, string\)

```csharp
public static bool DeleteItemByCaption(this ComWrapper<ICamApiModelFormerWithFixtures> com, string caption)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithFixtures](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithFixtures.md)\>

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithFixturesHelper_DeleteNode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFixtureNodeItem__"></a> DeleteNode\(ComWrapper<ICamApiModelFormerWithFixtures\>, ComWrapper<ICamApiFixtureNodeItem\>\)

```csharp
public static void DeleteNode(this ComWrapper<ICamApiModelFormerWithFixtures> com, ComWrapper<ICamApiFixtureNodeItem> item)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithFixtures](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithFixtures.md)\>

`item` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFixtureNodeItem](CAMAPI.ModelFormerTypes.ICamApiFixtureNodeItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithFixturesHelper_DuplicateConnector_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFixtureConnectorItem__"></a> DuplicateConnector\(ComWrapper<ICamApiModelFormerWithFixtures\>, ComWrapper<ICamApiFixtureConnectorItem\>\)

```csharp
public static ComWrapper<ICamApiFixtureConnectorItem> DuplicateConnector(this ComWrapper<ICamApiModelFormerWithFixtures> com, ComWrapper<ICamApiFixtureConnectorItem> item)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithFixtures](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithFixtures.md)\>

`item` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFixtureConnectorItem](CAMAPI.ModelFormerTypes.ICamApiFixtureConnectorItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFixtureConnectorItem](CAMAPI.ModelFormerTypes.ICamApiFixtureConnectorItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithFixturesHelper_FindConnector_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures__System_String_"></a> FindConnector\(ComWrapper<ICamApiModelFormerWithFixtures\>, string\)

```csharp
public static ComWrapper<ICamApiFixtureConnectorItem> FindConnector(this ComWrapper<ICamApiModelFormerWithFixtures> com, string caption)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithFixtures](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithFixtures.md)\>

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFixtureConnectorItem](CAMAPI.ModelFormerTypes.ICamApiFixtureConnectorItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithFixturesHelper_FindConnectorAt_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures__System_String_System_Int32_"></a> FindConnectorAt\(ComWrapper<ICamApiModelFormerWithFixtures\>, string, int\)

```csharp
public static ComWrapper<ICamApiFixtureConnectorItem> FindConnectorAt(this ComWrapper<ICamApiModelFormerWithFixtures> com, string caption, int occurrence)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithFixtures](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithFixtures.md)\>

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`occurrence` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFixtureConnectorItem](CAMAPI.ModelFormerTypes.ICamApiFixtureConnectorItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithFixturesHelper_ImportComponentFromFile_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures__System_String_"></a> ImportComponentFromFile\(ComWrapper<ICamApiModelFormerWithFixtures\>, string\)

```csharp
public static ComWrapper<ICamApiFixtureConnectorItem> ImportComponentFromFile(this ComWrapper<ICamApiModelFormerWithFixtures> com, string fileName)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithFixtures](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithFixtures.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFixtureConnectorItem](CAMAPI.ModelFormerTypes.ICamApiFixtureConnectorItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithFixturesHelper_IsFromPrevSetup_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures__"></a> IsFromPrevSetup\(ComWrapper<ICamApiModelFormerWithFixtures\>\)

```csharp
public static bool IsFromPrevSetup(this ComWrapper<ICamApiModelFormerWithFixtures> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithFixtures](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithFixtures.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithFixturesHelper_LibraryComponentCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures__"></a> LibraryComponentCount\(ComWrapper<ICamApiModelFormerWithFixtures\>\)

```csharp
public static int LibraryComponentCount(this ComWrapper<ICamApiModelFormerWithFixtures> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithFixtures](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithFixtures.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithFixturesHelper_LibraryComponentFile_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures__System_Int32_"></a> LibraryComponentFile\(ComWrapper<ICamApiModelFormerWithFixtures\>, int\)

```csharp
public static string LibraryComponentFile(this ComWrapper<ICamApiModelFormerWithFixtures> com, int index)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithFixtures](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithFixtures.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithFixturesHelper_SaveComponentToLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFixtureConnectorItem__System_String_"></a> SaveComponentToLibrary\(ComWrapper<ICamApiModelFormerWithFixtures\>, ComWrapper<ICamApiFixtureConnectorItem\>, string\)

Saves the component of the connector to the fixtures library under <code class="paramref">name</code>;
returns the path of the saved package.

```csharp
public static string SaveComponentToLibrary(this ComWrapper<ICamApiModelFormerWithFixtures> com, ComWrapper<ICamApiFixtureConnectorItem> item, string name)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithFixtures](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithFixtures.md)\>

`item` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFixtureConnectorItem](CAMAPI.ModelFormerTypes.ICamApiFixtureConnectorItem.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithFixturesHelper_SetIsFromPrevSetup_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithFixtures__System_Boolean_"></a> SetIsFromPrevSetup\(ComWrapper<ICamApiModelFormerWithFixtures\>, bool\)

```csharp
public static void SetIsFromPrevSetup(this ComWrapper<ICamApiModelFormerWithFixtures> com, bool value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithFixtures](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithFixtures.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

