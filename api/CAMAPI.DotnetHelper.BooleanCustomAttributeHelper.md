# <a id="CAMAPI_DotnetHelper_BooleanCustomAttributeHelper"></a> Class BooleanCustomAttributeHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)

```csharp
public static class BooleanCustomAttributeHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[BooleanCustomAttributeHelper](CAMAPI.DotnetHelper.BooleanCustomAttributeHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_BooleanCustomAttributeHelper_Description_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute__"></a> Description\(ComWrapper<ICamApiBooleanCustomAttribute\>\)

Detailed description of attribute visible for user.

```csharp
public static string Description(this ComWrapper<ICamApiBooleanCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_BooleanCustomAttributeHelper_InstanceID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute__"></a> InstanceID\(ComWrapper<ICamApiBooleanCustomAttribute\>\)

Unique identifier of the attribute in the object's attributes collection.

```csharp
public static Guid InstanceID(this ComWrapper<ICamApiBooleanCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_BooleanCustomAttributeHelper_IsUntyped_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute__"></a> IsUntyped\(ComWrapper<ICamApiBooleanCustomAttribute\>\)

The value is True only if the attribute is explicitly created as untyped (without declaration in any library).

```csharp
public static bool IsUntyped(this ComWrapper<ICamApiBooleanCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_BooleanCustomAttributeHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute__"></a> Name\(ComWrapper<ICamApiBooleanCustomAttribute\>\)

Name of attribute visible for user.

```csharp
public static string Name(this ComWrapper<ICamApiBooleanCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_BooleanCustomAttributeHelper_ParentInstanceID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute__"></a> ParentInstanceID\(ComWrapper<ICamApiBooleanCustomAttribute\>\)

Unique identifier of the attribute's parent in the object's attributes collection.

```csharp
public static Guid ParentInstanceID(this ComWrapper<ICamApiBooleanCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_BooleanCustomAttributeHelper_ReadOnly_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute__"></a> ReadOnly\(ComWrapper<ICamApiBooleanCustomAttribute\>\)

Define the possibility to change value of the attribute by user.

```csharp
public static bool ReadOnly(this ComWrapper<ICamApiBooleanCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_BooleanCustomAttributeHelper_SetDescription_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute__System_String_"></a> SetDescription\(ComWrapper<ICamApiBooleanCustomAttribute\>, string\)

Detailed description of attribute visible for user.

```csharp
public static void SetDescription(this ComWrapper<ICamApiBooleanCustomAttribute> attr, string value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_BooleanCustomAttributeHelper_SetName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute__System_String_"></a> SetName\(ComWrapper<ICamApiBooleanCustomAttribute\>, string\)

Name of attribute visible for user.

```csharp
public static void SetName(this ComWrapper<ICamApiBooleanCustomAttribute> attr, string value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_BooleanCustomAttributeHelper_SetReadOnly_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute__System_Boolean_"></a> SetReadOnly\(ComWrapper<ICamApiBooleanCustomAttribute\>, bool\)

Define the possibility to change value of the attribute by user.

```csharp
public static void SetReadOnly(this ComWrapper<ICamApiBooleanCustomAttribute> attr, bool value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_BooleanCustomAttributeHelper_SetTypeCategoryID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute__System_Guid_"></a> SetTypeCategoryID\(ComWrapper<ICamApiBooleanCustomAttribute\>, Guid\)

TypeID of parent category inside which the attribute should appear.

```csharp
public static void SetTypeCategoryID(this ComWrapper<ICamApiBooleanCustomAttribute> attr, Guid value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)\>

`value` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_BooleanCustomAttributeHelper_SetUnits_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute__System_String_"></a> SetUnits\(ComWrapper<ICamApiBooleanCustomAttribute\>, string\)

Measurement units of the attribute.

```csharp
public static void SetUnits(this ComWrapper<ICamApiBooleanCustomAttribute> attr, string value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_BooleanCustomAttributeHelper_SetValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute__System_Boolean_"></a> SetValue\(ComWrapper<ICamApiBooleanCustomAttribute\>, bool\)

Value of the attribute.

```csharp
public static void SetValue(this ComWrapper<ICamApiBooleanCustomAttribute> attr, bool value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_BooleanCustomAttributeHelper_SetVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute__System_Boolean_"></a> SetVisible\(ComWrapper<ICamApiBooleanCustomAttribute\>, bool\)

Visibility of the attribute for user.

```csharp
public static void SetVisible(this ComWrapper<ICamApiBooleanCustomAttribute> attr, bool value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_BooleanCustomAttributeHelper_TypeCategoryID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute__"></a> TypeCategoryID\(ComWrapper<ICamApiBooleanCustomAttribute\>\)

TypeID of parent category inside which the attribute should appear.

```csharp
public static Guid TypeCategoryID(this ComWrapper<ICamApiBooleanCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_BooleanCustomAttributeHelper_TypeID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute__"></a> TypeID\(ComWrapper<ICamApiBooleanCustomAttribute\>\)

Unique identifier of the attribute in a library of attributes.

```csharp
public static Guid TypeID(this ComWrapper<ICamApiBooleanCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_BooleanCustomAttributeHelper_Units_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute__"></a> Units\(ComWrapper<ICamApiBooleanCustomAttribute\>\)

Measurement units of the attribute.

```csharp
public static string Units(this ComWrapper<ICamApiBooleanCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_BooleanCustomAttributeHelper_Value_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute__"></a> Value\(ComWrapper<ICamApiBooleanCustomAttribute\>\)

Value of the attribute.

```csharp
public static bool Value(this ComWrapper<ICamApiBooleanCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_BooleanCustomAttributeHelper_ValueType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute__"></a> ValueType\(ComWrapper<ICamApiBooleanCustomAttribute\>\)

Type of value the attribute has.

```csharp
public static TCustomAttributeValueType ValueType(this ComWrapper<ICamApiBooleanCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)\>

#### Returns

 [TCustomAttributeValueType](CAMAPI.CustomAttributes.TCustomAttributeValueType.md)

### <a id="CAMAPI_DotnetHelper_BooleanCustomAttributeHelper_Visible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiBooleanCustomAttribute__"></a> Visible\(ComWrapper<ICamApiBooleanCustomAttribute\>\)

Visibility of the attribute for user.

```csharp
public static bool Visible(this ComWrapper<ICamApiBooleanCustomAttribute> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

