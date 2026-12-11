# <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper"></a> Class FloatCustomAttributeHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)

```csharp
public static class FloatCustomAttributeHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FloatCustomAttributeHelper](CAMAPI.DotnetHelper.FloatCustomAttributeHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper_Bounds_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute__"></a> Bounds\(ComWrapper<ICamApiFloatCustomAttribute\>\)

The limits for attribute value if the attribute has Range restriction.

```csharp
public static ComWrapper<ICamApiCustomAttributeFloatBounds> Bounds(this ComWrapper<ICamApiFloatCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeFloatBounds](CAMAPI.CustomAttributes.ICamApiCustomAttributeFloatBounds.md)\>

### <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper_Description_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute__"></a> Description\(ComWrapper<ICamApiFloatCustomAttribute\>\)

Detailed description of attribute visible for user.

```csharp
public static string Description(this ComWrapper<ICamApiFloatCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper_EnumValues_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute__"></a> EnumValues\(ComWrapper<ICamApiFloatCustomAttribute\>\)

The list of available values if the attribute has Enum restriction.

```csharp
public static ComWrapper<ICamApiAttributeFloatEnumValues> EnumValues(this ComWrapper<ICamApiFloatCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeFloatEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeFloatEnumValues.md)\>

### <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper_InstanceID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute__"></a> InstanceID\(ComWrapper<ICamApiFloatCustomAttribute\>\)

Unique identifier of the attribute in the object's attributes collection.

```csharp
public static Guid InstanceID(this ComWrapper<ICamApiFloatCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper_IsUntyped_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute__"></a> IsUntyped\(ComWrapper<ICamApiFloatCustomAttribute\>\)

The value is True only if the attribute is explicitly created as untyped (without declaration in any library).

```csharp
public static bool IsUntyped(this ComWrapper<ICamApiFloatCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute__"></a> Name\(ComWrapper<ICamApiFloatCustomAttribute\>\)

Name of attribute visible for user.

```csharp
public static string Name(this ComWrapper<ICamApiFloatCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper_ParentInstanceID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute__"></a> ParentInstanceID\(ComWrapper<ICamApiFloatCustomAttribute\>\)

Unique identifier of the attribute's parent in the object's attributes collection.

```csharp
public static Guid ParentInstanceID(this ComWrapper<ICamApiFloatCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper_ReadOnly_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute__"></a> ReadOnly\(ComWrapper<ICamApiFloatCustomAttribute\>\)

Define the possibility to change value of the attribute by user.

```csharp
public static bool ReadOnly(this ComWrapper<ICamApiFloatCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper_Restrictions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute__"></a> Restrictions\(ComWrapper<ICamApiFloatCustomAttribute\>\)

Restrictions for value of the attribute.

```csharp
public static TAttributeValueRestriction Restrictions(this ComWrapper<ICamApiFloatCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

#### Returns

 [TAttributeValueRestriction](CAMAPI.CustomAttributes.TAttributeValueRestriction.md)

### <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper_SetDescription_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute__System_String_"></a> SetDescription\(ComWrapper<ICamApiFloatCustomAttribute\>, string\)

Detailed description of attribute visible for user.

```csharp
public static void SetDescription(this ComWrapper<ICamApiFloatCustomAttribute> attr, string value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper_SetName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute__System_String_"></a> SetName\(ComWrapper<ICamApiFloatCustomAttribute\>, string\)

Name of attribute visible for user.

```csharp
public static void SetName(this ComWrapper<ICamApiFloatCustomAttribute> attr, string value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper_SetReadOnly_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute__System_Boolean_"></a> SetReadOnly\(ComWrapper<ICamApiFloatCustomAttribute\>, bool\)

Define the possibility to change value of the attribute by user.

```csharp
public static void SetReadOnly(this ComWrapper<ICamApiFloatCustomAttribute> attr, bool value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper_SetRestrictions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute__CAMAPI_CustomAttributes_TAttributeValueRestriction_"></a> SetRestrictions\(ComWrapper<ICamApiFloatCustomAttribute\>, TAttributeValueRestriction\)

Restrictions for value of the attribute.

```csharp
public static void SetRestrictions(this ComWrapper<ICamApiFloatCustomAttribute> attr, TAttributeValueRestriction value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

`value` [TAttributeValueRestriction](CAMAPI.CustomAttributes.TAttributeValueRestriction.md)

### <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper_SetTypeCategoryID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute__System_Guid_"></a> SetTypeCategoryID\(ComWrapper<ICamApiFloatCustomAttribute\>, Guid\)

TypeID of parent category inside which the attribute should appear.

```csharp
public static void SetTypeCategoryID(this ComWrapper<ICamApiFloatCustomAttribute> attr, Guid value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

`value` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper_SetUnits_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute__System_String_"></a> SetUnits\(ComWrapper<ICamApiFloatCustomAttribute\>, string\)

Measurement units of the attribute.

```csharp
public static void SetUnits(this ComWrapper<ICamApiFloatCustomAttribute> attr, string value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper_SetValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute__System_Double_"></a> SetValue\(ComWrapper<ICamApiFloatCustomAttribute\>, double\)

Value of the attribute.

```csharp
public static void SetValue(this ComWrapper<ICamApiFloatCustomAttribute> attr, double value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper_SetVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute__System_Boolean_"></a> SetVisible\(ComWrapper<ICamApiFloatCustomAttribute\>, bool\)

Visibility of the attribute for user.

```csharp
public static void SetVisible(this ComWrapper<ICamApiFloatCustomAttribute> attr, bool value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper_TypeCategoryID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute__"></a> TypeCategoryID\(ComWrapper<ICamApiFloatCustomAttribute\>\)

TypeID of parent category inside which the attribute should appear.

```csharp
public static Guid TypeCategoryID(this ComWrapper<ICamApiFloatCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper_TypeID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute__"></a> TypeID\(ComWrapper<ICamApiFloatCustomAttribute\>\)

Unique identifier of the attribute in a library of attributes.

```csharp
public static Guid TypeID(this ComWrapper<ICamApiFloatCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper_Units_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute__"></a> Units\(ComWrapper<ICamApiFloatCustomAttribute\>\)

Measurement units of the attribute.

```csharp
public static string Units(this ComWrapper<ICamApiFloatCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper_Value_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute__"></a> Value\(ComWrapper<ICamApiFloatCustomAttribute\>\)

Value of the attribute.

```csharp
public static double Value(this ComWrapper<ICamApiFloatCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper_ValueType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute__"></a> ValueType\(ComWrapper<ICamApiFloatCustomAttribute\>\)

Type of value the attribute has.

```csharp
public static TCustomAttributeValueType ValueType(this ComWrapper<ICamApiFloatCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

#### Returns

 [TCustomAttributeValueType](CAMAPI.CustomAttributes.TCustomAttributeValueType.md)

### <a id="CAMAPI_DotnetHelper_FloatCustomAttributeHelper_Visible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiFloatCustomAttribute__"></a> Visible\(ComWrapper<ICamApiFloatCustomAttribute\>\)

Visibility of the attribute for user.

```csharp
public static bool Visible(this ComWrapper<ICamApiFloatCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

