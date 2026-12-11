# <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper"></a> Class IntegerCustomAttributeHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)

```csharp
public static class IntegerCustomAttributeHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[IntegerCustomAttributeHelper](CAMAPI.DotnetHelper.IntegerCustomAttributeHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper_Bounds_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute__"></a> Bounds\(ComWrapper<ICamApiIntegerCustomAttribute\>\)

The limits for attribute value if the attribute has Range restriction.

```csharp
public static ComWrapper<ICamApiCustomAttributeIntegerBounds> Bounds(this ComWrapper<ICamApiIntegerCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeIntegerBounds](CAMAPI.CustomAttributes.ICamApiCustomAttributeIntegerBounds.md)\>

### <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper_Description_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute__"></a> Description\(ComWrapper<ICamApiIntegerCustomAttribute\>\)

Detailed description of attribute visible for user.

```csharp
public static string Description(this ComWrapper<ICamApiIntegerCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper_EnumValues_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute__"></a> EnumValues\(ComWrapper<ICamApiIntegerCustomAttribute\>\)

The list of available values if the attribute has Enum restriction.

```csharp
public static ComWrapper<ICamApiAttributeIntegerEnumValues> EnumValues(this ComWrapper<ICamApiIntegerCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeIntegerEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeIntegerEnumValues.md)\>

### <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper_InstanceID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute__"></a> InstanceID\(ComWrapper<ICamApiIntegerCustomAttribute\>\)

Unique identifier of the attribute in the object's attributes collection.

```csharp
public static Guid InstanceID(this ComWrapper<ICamApiIntegerCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper_IsUntyped_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute__"></a> IsUntyped\(ComWrapper<ICamApiIntegerCustomAttribute\>\)

The value is True only if the attribute is explicitly created as untyped (without declaration in any library).

```csharp
public static bool IsUntyped(this ComWrapper<ICamApiIntegerCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute__"></a> Name\(ComWrapper<ICamApiIntegerCustomAttribute\>\)

Name of attribute visible for user.

```csharp
public static string Name(this ComWrapper<ICamApiIntegerCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper_ParentInstanceID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute__"></a> ParentInstanceID\(ComWrapper<ICamApiIntegerCustomAttribute\>\)

Unique identifier of the attribute's parent in the object's attributes collection.

```csharp
public static Guid ParentInstanceID(this ComWrapper<ICamApiIntegerCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper_ReadOnly_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute__"></a> ReadOnly\(ComWrapper<ICamApiIntegerCustomAttribute\>\)

Define the possibility to change value of the attribute by user.

```csharp
public static bool ReadOnly(this ComWrapper<ICamApiIntegerCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper_Restrictions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute__"></a> Restrictions\(ComWrapper<ICamApiIntegerCustomAttribute\>\)

Restrictions for value of the attribute.

```csharp
public static TAttributeValueRestriction Restrictions(this ComWrapper<ICamApiIntegerCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

#### Returns

 [TAttributeValueRestriction](CAMAPI.CustomAttributes.TAttributeValueRestriction.md)

### <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper_SetDescription_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute__System_String_"></a> SetDescription\(ComWrapper<ICamApiIntegerCustomAttribute\>, string\)

Detailed description of attribute visible for user.

```csharp
public static void SetDescription(this ComWrapper<ICamApiIntegerCustomAttribute> attr, string value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper_SetName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute__System_String_"></a> SetName\(ComWrapper<ICamApiIntegerCustomAttribute\>, string\)

Name of attribute visible for user.

```csharp
public static void SetName(this ComWrapper<ICamApiIntegerCustomAttribute> attr, string value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper_SetReadOnly_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute__System_Boolean_"></a> SetReadOnly\(ComWrapper<ICamApiIntegerCustomAttribute\>, bool\)

Define the possibility to change value of the attribute by user.

```csharp
public static void SetReadOnly(this ComWrapper<ICamApiIntegerCustomAttribute> attr, bool value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper_SetRestrictions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute__CAMAPI_CustomAttributes_TAttributeValueRestriction_"></a> SetRestrictions\(ComWrapper<ICamApiIntegerCustomAttribute\>, TAttributeValueRestriction\)

Restrictions for value of the attribute.

```csharp
public static void SetRestrictions(this ComWrapper<ICamApiIntegerCustomAttribute> attr, TAttributeValueRestriction value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

`value` [TAttributeValueRestriction](CAMAPI.CustomAttributes.TAttributeValueRestriction.md)

### <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper_SetTypeCategoryID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute__System_Guid_"></a> SetTypeCategoryID\(ComWrapper<ICamApiIntegerCustomAttribute\>, Guid\)

TypeID of parent category inside which the attribute should appear.

```csharp
public static void SetTypeCategoryID(this ComWrapper<ICamApiIntegerCustomAttribute> attr, Guid value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

`value` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper_SetUnits_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute__System_String_"></a> SetUnits\(ComWrapper<ICamApiIntegerCustomAttribute\>, string\)

Measurement units of the attribute.

```csharp
public static void SetUnits(this ComWrapper<ICamApiIntegerCustomAttribute> attr, string value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper_SetValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute__System_Int32_"></a> SetValue\(ComWrapper<ICamApiIntegerCustomAttribute\>, int\)

Value of the attribute.

```csharp
public static void SetValue(this ComWrapper<ICamApiIntegerCustomAttribute> attr, int value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper_SetVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute__System_Boolean_"></a> SetVisible\(ComWrapper<ICamApiIntegerCustomAttribute\>, bool\)

Visibility of the attribute for user.

```csharp
public static void SetVisible(this ComWrapper<ICamApiIntegerCustomAttribute> attr, bool value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper_TypeCategoryID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute__"></a> TypeCategoryID\(ComWrapper<ICamApiIntegerCustomAttribute\>\)

TypeID of parent category inside which the attribute should appear.

```csharp
public static Guid TypeCategoryID(this ComWrapper<ICamApiIntegerCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper_TypeID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute__"></a> TypeID\(ComWrapper<ICamApiIntegerCustomAttribute\>\)

Unique identifier of the attribute in a library of attributes.

```csharp
public static Guid TypeID(this ComWrapper<ICamApiIntegerCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper_Units_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute__"></a> Units\(ComWrapper<ICamApiIntegerCustomAttribute\>\)

Measurement units of the attribute.

```csharp
public static string Units(this ComWrapper<ICamApiIntegerCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper_Value_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute__"></a> Value\(ComWrapper<ICamApiIntegerCustomAttribute\>\)

Value of the attribute.

```csharp
public static int Value(this ComWrapper<ICamApiIntegerCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper_ValueType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute__"></a> ValueType\(ComWrapper<ICamApiIntegerCustomAttribute\>\)

Type of value the attribute has.

```csharp
public static TCustomAttributeValueType ValueType(this ComWrapper<ICamApiIntegerCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

#### Returns

 [TCustomAttributeValueType](CAMAPI.CustomAttributes.TCustomAttributeValueType.md)

### <a id="CAMAPI_DotnetHelper_IntegerCustomAttributeHelper_Visible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiIntegerCustomAttribute__"></a> Visible\(ComWrapper<ICamApiIntegerCustomAttribute\>\)

Visibility of the attribute for user.

```csharp
public static bool Visible(this ComWrapper<ICamApiIntegerCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

