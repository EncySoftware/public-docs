# <a id="CAMAPI_DotnetHelper_CustomAttributeHelper"></a> Class CustomAttributeHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)

```csharp
public static class CustomAttributeHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CustomAttributeHelper](CAMAPI.DotnetHelper.CustomAttributeHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CustomAttributeHelper_Description_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttribute__"></a> Description\(ComWrapper<ICamApiCustomAttribute\>\)

Detailed description of attribute visible for user.

```csharp
public static string Description(this ComWrapper<ICamApiCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributeHelper_InstanceID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttribute__"></a> InstanceID\(ComWrapper<ICamApiCustomAttribute\>\)

Unique identifier of the attribute in the object's attributes collection.

```csharp
public static Guid InstanceID(this ComWrapper<ICamApiCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributeHelper_IsUntyped_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttribute__"></a> IsUntyped\(ComWrapper<ICamApiCustomAttribute\>\)

The value is True only if the attribute is explicitly created as untyped (without declaration in any library).

```csharp
public static bool IsUntyped(this ComWrapper<ICamApiCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributeHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttribute__"></a> Name\(ComWrapper<ICamApiCustomAttribute\>\)

Name of attribute visible for user.

```csharp
public static string Name(this ComWrapper<ICamApiCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributeHelper_ParentInstanceID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttribute__"></a> ParentInstanceID\(ComWrapper<ICamApiCustomAttribute\>\)

Unique identifier of the attribute's parent in the object's attributes collection.

```csharp
public static Guid ParentInstanceID(this ComWrapper<ICamApiCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributeHelper_SetDescription_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttribute__System_String_"></a> SetDescription\(ComWrapper<ICamApiCustomAttribute\>, string\)

Detailed description of attribute visible for user.

```csharp
public static void SetDescription(this ComWrapper<ICamApiCustomAttribute> attr, string value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributeHelper_SetName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttribute__System_String_"></a> SetName\(ComWrapper<ICamApiCustomAttribute\>, string\)

Name of attribute visible for user.

```csharp
public static void SetName(this ComWrapper<ICamApiCustomAttribute> attr, string value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributeHelper_SetTypeCategoryID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttribute__System_Guid_"></a> SetTypeCategoryID\(ComWrapper<ICamApiCustomAttribute\>, Guid\)

TypeID of parent category inside which the attribute should appear.

```csharp
public static void SetTypeCategoryID(this ComWrapper<ICamApiCustomAttribute> attr, Guid value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)\>

`value` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributeHelper_TypeCategoryID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttribute__"></a> TypeCategoryID\(ComWrapper<ICamApiCustomAttribute\>\)

TypeID of parent category inside which the attribute should appear.

```csharp
public static Guid TypeCategoryID(this ComWrapper<ICamApiCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributeHelper_TypeID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttribute__"></a> TypeID\(ComWrapper<ICamApiCustomAttribute\>\)

Unique identifier of the attribute in a library of attributes.

```csharp
public static Guid TypeID(this ComWrapper<ICamApiCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributeHelper_ValueType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttribute__"></a> ValueType\(ComWrapper<ICamApiCustomAttribute\>\)

Type of value the attribute has.

```csharp
public static TCustomAttributeValueType ValueType(this ComWrapper<ICamApiCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)\>

#### Returns

 [TCustomAttributeValueType](CAMAPI.CustomAttributes.TCustomAttributeValueType.md)

