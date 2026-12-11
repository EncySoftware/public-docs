# <a id="CAMAPI_DotnetHelper_StringCustomAttributeHelper"></a> Class StringCustomAttributeHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)

```csharp
public static class StringCustomAttributeHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[StringCustomAttributeHelper](CAMAPI.DotnetHelper.StringCustomAttributeHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_StringCustomAttributeHelper_Description_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiStringCustomAttribute__"></a> Description\(ComWrapper<ICamApiStringCustomAttribute\>\)

Detailed description of attribute visible for user.

```csharp
public static string Description(this ComWrapper<ICamApiStringCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_StringCustomAttributeHelper_EnumValues_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiStringCustomAttribute__"></a> EnumValues\(ComWrapper<ICamApiStringCustomAttribute\>\)

The list of available values if the attribute has Enum restriction.

```csharp
public static ComWrapper<ICamApiAttributeStringEnumValues> EnumValues(this ComWrapper<ICamApiStringCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeStringEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeStringEnumValues.md)\>

### <a id="CAMAPI_DotnetHelper_StringCustomAttributeHelper_InstanceID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiStringCustomAttribute__"></a> InstanceID\(ComWrapper<ICamApiStringCustomAttribute\>\)

Unique identifier of the attribute in the object's attributes collection.

```csharp
public static Guid InstanceID(this ComWrapper<ICamApiStringCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_StringCustomAttributeHelper_IsUntyped_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiStringCustomAttribute__"></a> IsUntyped\(ComWrapper<ICamApiStringCustomAttribute\>\)

The value is True only if the attribute is explicitly created as untyped (without declaration in any library).

```csharp
public static bool IsUntyped(this ComWrapper<ICamApiStringCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_StringCustomAttributeHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiStringCustomAttribute__"></a> Name\(ComWrapper<ICamApiStringCustomAttribute\>\)

Name of attribute visible for user.

```csharp
public static string Name(this ComWrapper<ICamApiStringCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_StringCustomAttributeHelper_ParentInstanceID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiStringCustomAttribute__"></a> ParentInstanceID\(ComWrapper<ICamApiStringCustomAttribute\>\)

Unique identifier of the attribute's parent in the object's attributes collection.

```csharp
public static Guid ParentInstanceID(this ComWrapper<ICamApiStringCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_StringCustomAttributeHelper_ReadOnly_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiStringCustomAttribute__"></a> ReadOnly\(ComWrapper<ICamApiStringCustomAttribute\>\)

Define the possibility to change value of the attribute by user.

```csharp
public static bool ReadOnly(this ComWrapper<ICamApiStringCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_StringCustomAttributeHelper_Restrictions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiStringCustomAttribute__"></a> Restrictions\(ComWrapper<ICamApiStringCustomAttribute\>\)

Restrictions for value of the attribute.

```csharp
public static TAttributeValueRestriction Restrictions(this ComWrapper<ICamApiStringCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

#### Returns

 [TAttributeValueRestriction](CAMAPI.CustomAttributes.TAttributeValueRestriction.md)

### <a id="CAMAPI_DotnetHelper_StringCustomAttributeHelper_SetDescription_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiStringCustomAttribute__System_String_"></a> SetDescription\(ComWrapper<ICamApiStringCustomAttribute\>, string\)

Detailed description of attribute visible for user.

```csharp
public static void SetDescription(this ComWrapper<ICamApiStringCustomAttribute> attr, string value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_StringCustomAttributeHelper_SetName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiStringCustomAttribute__System_String_"></a> SetName\(ComWrapper<ICamApiStringCustomAttribute\>, string\)

Name of attribute visible for user.

```csharp
public static void SetName(this ComWrapper<ICamApiStringCustomAttribute> attr, string value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_StringCustomAttributeHelper_SetReadOnly_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiStringCustomAttribute__System_Boolean_"></a> SetReadOnly\(ComWrapper<ICamApiStringCustomAttribute\>, bool\)

Define the possibility to change value of the attribute by user.

```csharp
public static void SetReadOnly(this ComWrapper<ICamApiStringCustomAttribute> attr, bool value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_StringCustomAttributeHelper_SetRestrictions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiStringCustomAttribute__CAMAPI_CustomAttributes_TAttributeValueRestriction_"></a> SetRestrictions\(ComWrapper<ICamApiStringCustomAttribute\>, TAttributeValueRestriction\)

Restrictions for value of the attribute.

```csharp
public static void SetRestrictions(this ComWrapper<ICamApiStringCustomAttribute> attr, TAttributeValueRestriction value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

`value` [TAttributeValueRestriction](CAMAPI.CustomAttributes.TAttributeValueRestriction.md)

### <a id="CAMAPI_DotnetHelper_StringCustomAttributeHelper_SetTypeCategoryID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiStringCustomAttribute__System_Guid_"></a> SetTypeCategoryID\(ComWrapper<ICamApiStringCustomAttribute\>, Guid\)

TypeID of parent category inside which the attribute should appear.

```csharp
public static void SetTypeCategoryID(this ComWrapper<ICamApiStringCustomAttribute> attr, Guid value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

`value` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_StringCustomAttributeHelper_SetUnits_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiStringCustomAttribute__System_String_"></a> SetUnits\(ComWrapper<ICamApiStringCustomAttribute\>, string\)

Measurement units of the attribute.

```csharp
public static void SetUnits(this ComWrapper<ICamApiStringCustomAttribute> attr, string value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_StringCustomAttributeHelper_SetValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiStringCustomAttribute__System_String_"></a> SetValue\(ComWrapper<ICamApiStringCustomAttribute\>, string\)

Value of the attribute.

```csharp
public static void SetValue(this ComWrapper<ICamApiStringCustomAttribute> attr, string value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_StringCustomAttributeHelper_SetVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiStringCustomAttribute__System_Boolean_"></a> SetVisible\(ComWrapper<ICamApiStringCustomAttribute\>, bool\)

Visibility of the attribute for user.

```csharp
public static void SetVisible(this ComWrapper<ICamApiStringCustomAttribute> attr, bool value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_StringCustomAttributeHelper_TypeCategoryID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiStringCustomAttribute__"></a> TypeCategoryID\(ComWrapper<ICamApiStringCustomAttribute\>\)

TypeID of parent category inside which the attribute should appear.

```csharp
public static Guid TypeCategoryID(this ComWrapper<ICamApiStringCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_StringCustomAttributeHelper_TypeID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiStringCustomAttribute__"></a> TypeID\(ComWrapper<ICamApiStringCustomAttribute\>\)

Unique identifier of the attribute in a library of attributes.

```csharp
public static Guid TypeID(this ComWrapper<ICamApiStringCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_StringCustomAttributeHelper_Units_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiStringCustomAttribute__"></a> Units\(ComWrapper<ICamApiStringCustomAttribute\>\)

Measurement units of the attribute.

```csharp
public static string Units(this ComWrapper<ICamApiStringCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_StringCustomAttributeHelper_Value_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiStringCustomAttribute__"></a> Value\(ComWrapper<ICamApiStringCustomAttribute\>\)

Value of the attribute.

```csharp
public static string Value(this ComWrapper<ICamApiStringCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_StringCustomAttributeHelper_ValueType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiStringCustomAttribute__"></a> ValueType\(ComWrapper<ICamApiStringCustomAttribute\>\)

Type of value the attribute has.

```csharp
public static TCustomAttributeValueType ValueType(this ComWrapper<ICamApiStringCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

#### Returns

 [TCustomAttributeValueType](CAMAPI.CustomAttributes.TCustomAttributeValueType.md)

### <a id="CAMAPI_DotnetHelper_StringCustomAttributeHelper_Visible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiStringCustomAttribute__"></a> Visible\(ComWrapper<ICamApiStringCustomAttribute\>\)

Visibility of the attribute for user.

```csharp
public static bool Visible(this ComWrapper<ICamApiStringCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

