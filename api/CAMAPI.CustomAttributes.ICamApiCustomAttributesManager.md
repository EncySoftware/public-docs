# <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesManager"></a> Interface ICamApiCustomAttributesManager

Namespace: [CAMAPI.CustomAttributes](CAMAPI.CustomAttributes.md)  
Assembly: CAMAPI.CustomAttributes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("C9B2DB5E-36EC-4C9C-9D9A-2790E23F3FFF")]
public interface ICamApiCustomAttributesManager
```

## Properties

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesManager_ApplicationLibraries"></a> ApplicationLibraries

```csharp
ICamApiCustomAttributesLibraryList ApplicationLibraries { get; }
```

#### Property Value

 [ICamApiCustomAttributesLibraryList](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibraryList.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesManager_AttributeTypesTree"></a> AttributeTypesTree

```csharp
ICamApiCustomAttributesTree AttributeTypesTree { get; }
```

#### Property Value

 [ICamApiCustomAttributesTree](CAMAPI.CustomAttributes.ICamApiCustomAttributesTree.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesManager_Classes"></a> Classes

```csharp
ICamApiCustomAttributeClassList Classes { get; }
```

#### Property Value

 [ICamApiCustomAttributeClassList](CAMAPI.CustomAttributes.ICamApiCustomAttributeClassList.md)

## Methods

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesManager_CreateArrayType"></a> CreateArrayType\(\)

```csharp
ICamApiCustomAttributesArray CreateArrayType()
```

#### Returns

 [ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesManager_CreateAttributeType_System_String_"></a> CreateAttributeType\(string\)

```csharp
ICamApiCustomAttribute CreateAttributeType(string ClassName)
```

#### Parameters

`ClassName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesManager_CreateBooleanType"></a> CreateBooleanType\(\)

```csharp
ICamApiBooleanCustomAttribute CreateBooleanType()
```

#### Returns

 [ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesManager_CreateCategoryType"></a> CreateCategoryType\(\)

```csharp
ICamApiCustomAttributeCategory CreateCategoryType()
```

#### Returns

 [ICamApiCustomAttributeCategory](CAMAPI.CustomAttributes.ICamApiCustomAttributeCategory.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesManager_CreateFloatType"></a> CreateFloatType\(\)

```csharp
ICamApiFloatCustomAttribute CreateFloatType()
```

#### Returns

 [ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesManager_CreateIntegerType"></a> CreateIntegerType\(\)

```csharp
ICamApiIntegerCustomAttribute CreateIntegerType()
```

#### Returns

 [ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesManager_CreateNewLibrary"></a> CreateNewLibrary\(\)

```csharp
ICamApiCustomAttributesLibrary CreateNewLibrary()
```

#### Returns

 [ICamApiCustomAttributesLibrary](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibrary.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesManager_CreateStringType"></a> CreateStringType\(\)

```csharp
ICamApiStringCustomAttribute CreateStringType()
```

#### Returns

 [ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesManager_GetAttributesForObject_CAMAPI_CustomAttributes_ICamApiObjectWithAttributes_"></a> GetAttributesForObject\(ICamApiObjectWithAttributes\)

```csharp
ICamApiCustomAttributesTree GetAttributesForObject(ICamApiObjectWithAttributes AnObject)
```

#### Parameters

`AnObject` [ICamApiObjectWithAttributes](CAMAPI.CustomAttributes.ICamApiObjectWithAttributes.md)

#### Returns

 [ICamApiCustomAttributesTree](CAMAPI.CustomAttributes.ICamApiCustomAttributesTree.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesManager_LoadExistingLibrary_System_String_"></a> LoadExistingLibrary\(string\)

```csharp
ICamApiCustomAttributesLibrary LoadExistingLibrary(string LibraryFileName)
```

#### Parameters

`LibraryFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiCustomAttributesLibrary](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibrary.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesManager_MakeCopyOfLibrary_System_String_System_String_"></a> MakeCopyOfLibrary\(string, string\)

```csharp
ICamApiCustomAttributesLibrary MakeCopyOfLibrary(string SourceLibraryFileName, string TargetLibraryFileName)
```

#### Parameters

`SourceLibraryFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`TargetLibraryFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiCustomAttributesLibrary](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibrary.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesManager_SaveLibrary_CAMAPI_CustomAttributes_ICamApiCustomAttributesLibrary_System_String_"></a> SaveLibrary\(ICamApiCustomAttributesLibrary, string\)

```csharp
bool SaveLibrary(ICamApiCustomAttributesLibrary Lib, string LibraryFileName)
```

#### Parameters

`Lib` [ICamApiCustomAttributesLibrary](CAMAPI.CustomAttributes.ICamApiCustomAttributesLibrary.md)

`LibraryFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

