# <a id="CAMIPC_DotnetHelper_ModelFormerWithFixturesHelper"></a> Class ModelFormerWithFixturesHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelFormerWithFixtures](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithFixtures.md)

```csharp
public static class ModelFormerWithFixturesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithFixturesHelper](CAMIPC.DotnetHelper.ModelFormerWithFixturesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelFormerWithFixturesHelper_AddChuck_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithFixtures__"></a> AddChuck\(ComWrapper<ICamIpcModelFormerWithFixtures\>\)

```csharp
public static ComWrapper<ICamIpcFixtureConnectorItem> AddChuck(this ComWrapper<ICamIpcModelFormerWithFixtures> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithFixtures](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithFixtures.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureConnectorItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureConnectorItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithFixturesHelper_AddClamp_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithFixtures__"></a> AddClamp\(ComWrapper<ICamIpcModelFormerWithFixtures\>\)

```csharp
public static ComWrapper<ICamIpcFixtureConnectorItem> AddClamp(this ComWrapper<ICamIpcModelFormerWithFixtures> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithFixtures](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithFixtures.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureConnectorItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureConnectorItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithFixturesHelper_AddNode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithFixtures__"></a> AddNode\(ComWrapper<ICamIpcModelFormerWithFixtures\>\)

```csharp
public static ComWrapper<ICamIpcFixtureNodeItem> AddNode(this ComWrapper<ICamIpcModelFormerWithFixtures> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithFixtures](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithFixtures.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureNodeItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureNodeItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithFixturesHelper_AddVise_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithFixtures__"></a> AddVise\(ComWrapper<ICamIpcModelFormerWithFixtures\>\)

```csharp
public static ComWrapper<ICamIpcFixtureConnectorItem> AddVise(this ComWrapper<ICamIpcModelFormerWithFixtures> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithFixtures](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithFixtures.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureConnectorItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureConnectorItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithFixturesHelper_AsWithFixtures_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormer__"></a> AsWithFixtures\(ComWrapper<ICamIpcModelFormer\>\)

QueryInterface on a generic [ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md). Check <code>.IsNull</code>
if the former does not support fixtures.

```csharp
public static ComWrapper<ICamIpcModelFormerWithFixtures> AsWithFixtures(this ComWrapper<ICamIpcModelFormer> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithFixtures](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithFixtures.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithFixturesHelper_FindConnector_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithFixtures__System_String_"></a> FindConnector\(ComWrapper<ICamIpcModelFormerWithFixtures\>, string\)

```csharp
public static ComWrapper<ICamIpcFixtureConnectorItem> FindConnector(this ComWrapper<ICamIpcModelFormerWithFixtures> com, string caption)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithFixtures](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithFixtures.md)\>

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureConnectorItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureConnectorItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithFixturesHelper_ImportComponentFromFile_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithFixtures__System_String_"></a> ImportComponentFromFile\(ComWrapper<ICamIpcModelFormerWithFixtures\>, string\)

```csharp
public static ComWrapper<ICamIpcFixtureConnectorItem> ImportComponentFromFile(this ComWrapper<ICamIpcModelFormerWithFixtures> com, string fileName)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithFixtures](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithFixtures.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureConnectorItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureConnectorItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithFixturesHelper_LibraryComponentCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithFixtures__"></a> LibraryComponentCount\(ComWrapper<ICamIpcModelFormerWithFixtures\>\)

```csharp
public static int LibraryComponentCount(this ComWrapper<ICamIpcModelFormerWithFixtures> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithFixtures](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithFixtures.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithFixturesHelper_LibraryComponentFile_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithFixtures__System_Int32_"></a> LibraryComponentFile\(ComWrapper<ICamIpcModelFormerWithFixtures\>, int\)

```csharp
public static string LibraryComponentFile(this ComWrapper<ICamIpcModelFormerWithFixtures> com, int index)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithFixtures](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithFixtures.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

