# <a id="CAMAPI_DotnetHelper_ExtensionVersionListHelper"></a> Class ExtensionVersionListHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiExtensionVersionList](CAMAPI.Extensions.ICamApiExtensionVersionList.md)

```csharp
public static class ExtensionVersionListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionVersionListHelper](CAMAPI.DotnetHelper.ExtensionVersionListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionVersionListHelper_Add_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionVersionList__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionVersion__"></a> Add\(ComWrapper<ICamApiExtensionVersionList\>, ComWrapper<ICamApiExtensionVersion\>\)

Add a copy of a version created by CreateExtensionVersion; throws when its Version is empty or the list already
has a version with the same Version text, compared ignoring case

```csharp
public static void Add(this ComWrapper<ICamApiExtensionVersionList> listCom, ComWrapper<ICamApiExtensionVersion> versionCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersionList](CAMAPI.Extensions.ICamApiExtensionVersionList.md)\>

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersion](CAMAPI.Extensions.ICamApiExtensionVersion.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionVersionListHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionVersionList__"></a> Count\(ComWrapper<ICamApiExtensionVersionList\>\)

Count of versions

```csharp
public static int Count(this ComWrapper<ICamApiExtensionVersionList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersionList](CAMAPI.Extensions.ICamApiExtensionVersionList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ExtensionVersionListHelper_GetItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionVersionList__System_Int32_"></a> GetItem\(ComWrapper<ICamApiExtensionVersionList\>, int\)

Version by zero-based index

```csharp
public static ComWrapper<ICamApiExtensionVersion> GetItem(this ComWrapper<ICamApiExtensionVersionList> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersionList](CAMAPI.Extensions.ICamApiExtensionVersionList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersion](CAMAPI.Extensions.ICamApiExtensionVersion.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionVersionListHelper_GetStoreLink_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionVersionList__"></a> GetStoreLink\(ComWrapper<ICamApiExtensionVersionList\>\)

Link that opens the card of the extension in the extension store of the start page; open it through the shell.
Versions are installed by the store, not by the extension

```csharp
public static string GetStoreLink(this ComWrapper<ICamApiExtensionVersionList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersionList](CAMAPI.Extensions.ICamApiExtensionVersionList.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionVersionListHelper_SetStoreLink_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionVersionList__System_String_"></a> SetStoreLink\(ComWrapper<ICamApiExtensionVersionList\>, string\)

Set link that opens the card of the extension in the extension store of the start page

```csharp
public static void SetStoreLink(this ComWrapper<ICamApiExtensionVersionList> listCom, string value)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersionList](CAMAPI.Extensions.ICamApiExtensionVersionList.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

