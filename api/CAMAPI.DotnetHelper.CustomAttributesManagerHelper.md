# <a id="CAMAPI_DotnetHelper_CustomAttributesManagerHelper"></a> Class CustomAttributesManagerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCustomAttributesManager](CAMAPI.CustomAttributes.ICamApiCustomAttributesManager.md)

```csharp
public static class CustomAttributesManagerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CustomAttributesManagerHelper](CAMAPI.DotnetHelper.CustomAttributesManagerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CustomAttributesManagerHelper_ApplicationLibraries_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesManager__"></a> ApplicationLibraries\(ComWrapper<ICamApiCustomAttributesManager\>\)

The list of libraries attached to the application.

```csharp
public static ComWrapper<ICamApiCustomAttributesLibraryList> ApplicationLibraries(this ComWrapper<ICamApiCustomAttributesManager> mngr)
```

#### Parameters

`mngr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesManager](CAMAPI.CustomAttributes.ICamApiCustomAttributesManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesLibraryList](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibraryList.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesManagerHelper_AttributeTypesTree_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesManager__"></a> AttributeTypesTree\(ComWrapper<ICamApiCustomAttributesManager\>\)

The tree of attributes created from all active libraries.

```csharp
public static ComWrapper<ICamApiCustomAttributesTree> AttributeTypesTree(this ComWrapper<ICamApiCustomAttributesManager> mngr)
```

#### Parameters

`mngr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesManager](CAMAPI.CustomAttributes.ICamApiCustomAttributesManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTree](CAMAPI.CustomAttributes.ICamApiCustomAttributesTree.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesManagerHelper_Classes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesManager__"></a> Classes\(ComWrapper<ICamApiCustomAttributesManager\>\)

The list of classes of attributes.

```csharp
public static ComWrapper<ICamApiCustomAttributeClassList> Classes(this ComWrapper<ICamApiCustomAttributesManager> mngr)
```

#### Parameters

`mngr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesManager](CAMAPI.CustomAttributes.ICamApiCustomAttributesManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeClassList](CAMAPI.CustomAttributes.ICamApiCustomAttributeClassList.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesManagerHelper_CreateArrayType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesManager__"></a> CreateArrayType\(ComWrapper<ICamApiCustomAttributesManager\>\)

Create attribute of the [ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md) type to place it inside library.

```csharp
public static ComWrapper<ICamApiCustomAttributesArray> CreateArrayType(this ComWrapper<ICamApiCustomAttributesManager> mngr)
```

#### Parameters

`mngr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesManager](CAMAPI.CustomAttributes.ICamApiCustomAttributesManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesManagerHelper_CreateAttributeType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesManager__System_String_"></a> CreateAttributeType\(ComWrapper<ICamApiCustomAttributesManager\>, string\)

Create attribute of the given ClassName class to place it inside library.

```csharp
public static ComWrapper<ICamApiCustomAttribute> CreateAttributeType(this ComWrapper<ICamApiCustomAttributesManager> mngr, string className)
```

#### Parameters

`mngr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesManager](CAMAPI.CustomAttributes.ICamApiCustomAttributesManager.md)\>

`className` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesManagerHelper_CreateBooleanType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesManager__"></a> CreateBooleanType\(ComWrapper<ICamApiCustomAttributesManager\>\)

Create attribute of the [ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md) type to place it inside library.

```csharp
public static ComWrapper<ICamApiBooleanCustomAttribute> CreateBooleanType(this ComWrapper<ICamApiCustomAttributesManager> mngr)
```

#### Parameters

`mngr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesManager](CAMAPI.CustomAttributes.ICamApiCustomAttributesManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesManagerHelper_CreateCategoryType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesManager__"></a> CreateCategoryType\(ComWrapper<ICamApiCustomAttributesManager\>\)

Create attribute of the [ICamApiCustomAttributeCategory](CAMAPI.CustomAttributes.ICamApiCustomAttributeCategory.md) type to place it inside library.

```csharp
public static ComWrapper<ICamApiCustomAttributeCategory> CreateCategoryType(this ComWrapper<ICamApiCustomAttributesManager> mngr)
```

#### Parameters

`mngr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesManager](CAMAPI.CustomAttributes.ICamApiCustomAttributesManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeCategory](CAMAPI.CustomAttributes.ICamApiCustomAttributeCategory.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesManagerHelper_CreateFloatType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesManager__"></a> CreateFloatType\(ComWrapper<ICamApiCustomAttributesManager\>\)

Create attribute of the [ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md) type to place it inside library.

```csharp
public static ComWrapper<ICamApiFloatCustomAttribute> CreateFloatType(this ComWrapper<ICamApiCustomAttributesManager> mngr)
```

#### Parameters

`mngr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesManager](CAMAPI.CustomAttributes.ICamApiCustomAttributesManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesManagerHelper_CreateIntegerType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesManager__"></a> CreateIntegerType\(ComWrapper<ICamApiCustomAttributesManager\>\)

Create attribute of the [ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md) type to place it inside library.

```csharp
public static ComWrapper<ICamApiIntegerCustomAttribute> CreateIntegerType(this ComWrapper<ICamApiCustomAttributesManager> mngr)
```

#### Parameters

`mngr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesManager](CAMAPI.CustomAttributes.ICamApiCustomAttributesManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesManagerHelper_CreateNewLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesManager__"></a> CreateNewLibrary\(ComWrapper<ICamApiCustomAttributesManager\>\)

Create a new library file.

```csharp
public static ComWrapper<ICamApiCustomAttributesLibrary> CreateNewLibrary(this ComWrapper<ICamApiCustomAttributesManager> mngr)
```

#### Parameters

`mngr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesManager](CAMAPI.CustomAttributes.ICamApiCustomAttributesManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesLibrary](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibrary.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesManagerHelper_CreateStringType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesManager__"></a> CreateStringType\(ComWrapper<ICamApiCustomAttributesManager\>\)

Create attribute of the [ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md) type to place it inside library.

```csharp
public static ComWrapper<ICamApiStringCustomAttribute> CreateStringType(this ComWrapper<ICamApiCustomAttributesManager> mngr)
```

#### Parameters

`mngr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesManager](CAMAPI.CustomAttributes.ICamApiCustomAttributesManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesManagerHelper_GetAttributesForObject_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesManager__CAMAPI_CustomAttributes_ICamApiObjectWithAttributes_"></a> GetAttributesForObject\(ComWrapper<ICamApiCustomAttributesManager\>, ICamApiObjectWithAttributes\)

Get list of attributes applicable for the object.

```csharp
public static ComWrapper<ICamApiCustomAttributesTree> GetAttributesForObject(this ComWrapper<ICamApiCustomAttributesManager> mngr, ICamApiObjectWithAttributes anObject)
```

#### Parameters

`mngr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesManager](CAMAPI.CustomAttributes.ICamApiCustomAttributesManager.md)\>

`anObject` [ICamApiObjectWithAttributes](CAMAPI.CustomAttributes.ICamApiObjectWithAttributes.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTree](CAMAPI.CustomAttributes.ICamApiCustomAttributesTree.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesManagerHelper_LoadExistingLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesManager__System_String_"></a> LoadExistingLibrary\(ComWrapper<ICamApiCustomAttributesManager\>, string\)

Load existing library from file.

```csharp
public static ComWrapper<ICamApiCustomAttributesLibrary> LoadExistingLibrary(this ComWrapper<ICamApiCustomAttributesManager> mngr, string libraryFileName)
```

#### Parameters

`mngr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesManager](CAMAPI.CustomAttributes.ICamApiCustomAttributesManager.md)\>

`libraryFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesLibrary](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibrary.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesManagerHelper_MakeCopyOfLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesManager__System_String_System_String_"></a> MakeCopyOfLibrary\(ComWrapper<ICamApiCustomAttributesManager\>, string, string\)

Creates a copy of library with SourceLibraryFileName and saves it to TargetLibraryFileName.
Makes unique LibraryID for the new library and resets LibraryVersion.

```csharp
public static ComWrapper<ICamApiCustomAttributesLibrary> MakeCopyOfLibrary(this ComWrapper<ICamApiCustomAttributesManager> mngr, string sourceLibraryFileName, string targetLibraryFileName)
```

#### Parameters

`mngr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesManager](CAMAPI.CustomAttributes.ICamApiCustomAttributesManager.md)\>

`sourceLibraryFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`targetLibraryFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesLibrary](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibrary.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesManagerHelper_SaveLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesManager__CAMAPI_CustomAttributes_ICamApiCustomAttributesLibrary_System_String_"></a> SaveLibrary\(ComWrapper<ICamApiCustomAttributesManager\>, ICamApiCustomAttributesLibrary, string\)

Save the library to file with specified name.
If the 'LibraryFileName' parameter is empty then the library will be saved to the 'Lib.FileName' file.
Returns true if success.

```csharp
public static bool SaveLibrary(this ComWrapper<ICamApiCustomAttributesManager> mngr, ICamApiCustomAttributesLibrary lib, string libraryFileName)
```

#### Parameters

`mngr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesManager](CAMAPI.CustomAttributes.ICamApiCustomAttributesManager.md)\>

`lib` [ICamApiCustomAttributesLibrary](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibrary.md)

`libraryFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

