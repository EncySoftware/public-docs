# <a id="CAMAPI_DotnetHelper_CustomAttributeCategoryHelper"></a> Class CustomAttributeCategoryHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCustomAttributeCategory](CAMAPI.CustomAttributes.ICamApiCustomAttributeCategory.md)

```csharp
public static class CustomAttributeCategoryHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CustomAttributeCategoryHelper](CAMAPI.DotnetHelper.CustomAttributeCategoryHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CustomAttributeCategoryHelper_Description_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeCategory__"></a> Description\(ComWrapper<ICamApiCustomAttributeCategory\>\)

Detailed description of attribute visible for user.

```csharp
public static string Description(this ComWrapper<ICamApiCustomAttributeCategory> category)
```

#### Parameters

`category` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeCategory](CAMAPI.CustomAttributes.ICamApiCustomAttributeCategory.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributeCategoryHelper_InstanceID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeCategory__"></a> InstanceID\(ComWrapper<ICamApiCustomAttributeCategory\>\)

Unique identifier of the attribute in the object's attributes collection.

```csharp
public static Guid InstanceID(this ComWrapper<ICamApiCustomAttributeCategory> category)
```

#### Parameters

`category` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeCategory](CAMAPI.CustomAttributes.ICamApiCustomAttributeCategory.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributeCategoryHelper_IsUntyped_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeCategory__"></a> IsUntyped\(ComWrapper<ICamApiCustomAttributeCategory\>\)

The value is True only if the attribute is explicitly created as untyped (without declaration in any library).

```csharp
public static bool IsUntyped(this ComWrapper<ICamApiCustomAttributeCategory> category)
```

#### Parameters

`category` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeCategory](CAMAPI.CustomAttributes.ICamApiCustomAttributeCategory.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributeCategoryHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeCategory__"></a> Name\(ComWrapper<ICamApiCustomAttributeCategory\>\)

Name of attribute visible for user.

```csharp
public static string Name(this ComWrapper<ICamApiCustomAttributeCategory> category)
```

#### Parameters

`category` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeCategory](CAMAPI.CustomAttributes.ICamApiCustomAttributeCategory.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributeCategoryHelper_ParentInstanceID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeCategory__"></a> ParentInstanceID\(ComWrapper<ICamApiCustomAttributeCategory\>\)

Unique identifier of the attribute's parent in the object's attributes collection.

```csharp
public static Guid ParentInstanceID(this ComWrapper<ICamApiCustomAttributeCategory> category)
```

#### Parameters

`category` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeCategory](CAMAPI.CustomAttributes.ICamApiCustomAttributeCategory.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributeCategoryHelper_SetDescription_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeCategory__System_String_"></a> SetDescription\(ComWrapper<ICamApiCustomAttributeCategory\>, string\)

Detailed description of attribute visible for user.

```csharp
public static void SetDescription(this ComWrapper<ICamApiCustomAttributeCategory> category, string value)
```

#### Parameters

`category` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeCategory](CAMAPI.CustomAttributes.ICamApiCustomAttributeCategory.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributeCategoryHelper_SetName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeCategory__System_String_"></a> SetName\(ComWrapper<ICamApiCustomAttributeCategory\>, string\)

Name of attribute visible for user.

```csharp
public static void SetName(this ComWrapper<ICamApiCustomAttributeCategory> category, string value)
```

#### Parameters

`category` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeCategory](CAMAPI.CustomAttributes.ICamApiCustomAttributeCategory.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributeCategoryHelper_SetTransparent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeCategory__System_Boolean_"></a> SetTransparent\(ComWrapper<ICamApiCustomAttributeCategory\>, bool\)

If transparent is False then the category itself will be invisible, but children attributes will be shown at parent level directly.

```csharp
public static void SetTransparent(this ComWrapper<ICamApiCustomAttributeCategory> category, bool value)
```

#### Parameters

`category` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeCategory](CAMAPI.CustomAttributes.ICamApiCustomAttributeCategory.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributeCategoryHelper_SetTypeCategoryID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeCategory__System_Guid_"></a> SetTypeCategoryID\(ComWrapper<ICamApiCustomAttributeCategory\>, Guid\)

TypeID of parent category inside which the attribute should appear.

```csharp
public static void SetTypeCategoryID(this ComWrapper<ICamApiCustomAttributeCategory> category, Guid value)
```

#### Parameters

`category` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeCategory](CAMAPI.CustomAttributes.ICamApiCustomAttributeCategory.md)\>

`value` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributeCategoryHelper_Transparent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeCategory__"></a> Transparent\(ComWrapper<ICamApiCustomAttributeCategory\>\)

If transparent is False then the category itself will be invisible, but children attributes will be shown at parent level directly.

```csharp
public static bool Transparent(this ComWrapper<ICamApiCustomAttributeCategory> category)
```

#### Parameters

`category` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeCategory](CAMAPI.CustomAttributes.ICamApiCustomAttributeCategory.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributeCategoryHelper_TypeCategoryID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeCategory__"></a> TypeCategoryID\(ComWrapper<ICamApiCustomAttributeCategory\>\)

TypeID of parent category inside which the attribute should appear.

```csharp
public static Guid TypeCategoryID(this ComWrapper<ICamApiCustomAttributeCategory> category)
```

#### Parameters

`category` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeCategory](CAMAPI.CustomAttributes.ICamApiCustomAttributeCategory.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributeCategoryHelper_TypeID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeCategory__"></a> TypeID\(ComWrapper<ICamApiCustomAttributeCategory\>\)

Unique identifier of the attribute in a library of attributes.

```csharp
public static Guid TypeID(this ComWrapper<ICamApiCustomAttributeCategory> category)
```

#### Parameters

`category` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeCategory](CAMAPI.CustomAttributes.ICamApiCustomAttributeCategory.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributeCategoryHelper_ValueType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeCategory__"></a> ValueType\(ComWrapper<ICamApiCustomAttributeCategory\>\)

Type of value the attribute has.

```csharp
public static TCustomAttributeValueType ValueType(this ComWrapper<ICamApiCustomAttributeCategory> category)
```

#### Parameters

`category` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeCategory](CAMAPI.CustomAttributes.ICamApiCustomAttributeCategory.md)\>

#### Returns

 [TCustomAttributeValueType](CAMAPI.CustomAttributes.TCustomAttributeValueType.md)

