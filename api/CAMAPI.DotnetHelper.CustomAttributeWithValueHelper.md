# <a id="CAMAPI_DotnetHelper_CustomAttributeWithValueHelper"></a> Class CustomAttributeWithValueHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCustomAttributeWithValue](CAMAPI.CustomAttributes.ICamApiCustomAttributeWithValue.md)

```csharp
public static class CustomAttributeWithValueHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CustomAttributeWithValueHelper](CAMAPI.DotnetHelper.CustomAttributeWithValueHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CustomAttributeWithValueHelper_Description_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeWithValue__"></a> Description\(ComWrapper<ICamApiCustomAttributeWithValue\>\)

Detailed description of attribute visible for user.

```csharp
public static string Description(this ComWrapper<ICamApiCustomAttributeWithValue> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeWithValue](CAMAPI.CustomAttributes.ICamApiCustomAttributeWithValue.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributeWithValueHelper_InstanceID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeWithValue__"></a> InstanceID\(ComWrapper<ICamApiCustomAttributeWithValue\>\)

Unique identifier of the attribute in the object's attributes collection.

```csharp
public static Guid InstanceID(this ComWrapper<ICamApiCustomAttributeWithValue> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeWithValue](CAMAPI.CustomAttributes.ICamApiCustomAttributeWithValue.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributeWithValueHelper_IsUntyped_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeWithValue__"></a> IsUntyped\(ComWrapper<ICamApiCustomAttributeWithValue\>\)

The value is True only if the attribute is explicitly created as untyped (without declaration in any library).

```csharp
public static bool IsUntyped(this ComWrapper<ICamApiCustomAttributeWithValue> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeWithValue](CAMAPI.CustomAttributes.ICamApiCustomAttributeWithValue.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributeWithValueHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeWithValue__"></a> Name\(ComWrapper<ICamApiCustomAttributeWithValue\>\)

Name of attribute visible for user.

```csharp
public static string Name(this ComWrapper<ICamApiCustomAttributeWithValue> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeWithValue](CAMAPI.CustomAttributes.ICamApiCustomAttributeWithValue.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributeWithValueHelper_ParentInstanceID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeWithValue__"></a> ParentInstanceID\(ComWrapper<ICamApiCustomAttributeWithValue\>\)

Unique identifier of the attribute's parent in the object's attributes collection.

```csharp
public static Guid ParentInstanceID(this ComWrapper<ICamApiCustomAttributeWithValue> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeWithValue](CAMAPI.CustomAttributes.ICamApiCustomAttributeWithValue.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributeWithValueHelper_ReadOnly_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeWithValue__"></a> ReadOnly\(ComWrapper<ICamApiCustomAttributeWithValue\>\)

Define the possibility to change value of the attribute by user.

```csharp
public static bool ReadOnly(this ComWrapper<ICamApiCustomAttributeWithValue> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeWithValue](CAMAPI.CustomAttributes.ICamApiCustomAttributeWithValue.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributeWithValueHelper_SetDescription_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeWithValue__System_String_"></a> SetDescription\(ComWrapper<ICamApiCustomAttributeWithValue\>, string\)

Detailed description of attribute visible for user.

```csharp
public static void SetDescription(this ComWrapper<ICamApiCustomAttributeWithValue> attr, string value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeWithValue](CAMAPI.CustomAttributes.ICamApiCustomAttributeWithValue.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributeWithValueHelper_SetName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeWithValue__System_String_"></a> SetName\(ComWrapper<ICamApiCustomAttributeWithValue\>, string\)

Name of attribute visible for user.

```csharp
public static void SetName(this ComWrapper<ICamApiCustomAttributeWithValue> attr, string value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeWithValue](CAMAPI.CustomAttributes.ICamApiCustomAttributeWithValue.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributeWithValueHelper_SetReadOnly_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeWithValue__System_Boolean_"></a> SetReadOnly\(ComWrapper<ICamApiCustomAttributeWithValue\>, bool\)

Define the possibility to change value of the attribute by user.

```csharp
public static void SetReadOnly(this ComWrapper<ICamApiCustomAttributeWithValue> attr, bool value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeWithValue](CAMAPI.CustomAttributes.ICamApiCustomAttributeWithValue.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributeWithValueHelper_SetTypeCategoryID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeWithValue__System_Guid_"></a> SetTypeCategoryID\(ComWrapper<ICamApiCustomAttributeWithValue\>, Guid\)

TypeID of parent category inside which the attribute should appear.

```csharp
public static void SetTypeCategoryID(this ComWrapper<ICamApiCustomAttributeWithValue> attr, Guid value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeWithValue](CAMAPI.CustomAttributes.ICamApiCustomAttributeWithValue.md)\>

`value` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributeWithValueHelper_SetUnits_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeWithValue__System_String_"></a> SetUnits\(ComWrapper<ICamApiCustomAttributeWithValue\>, string\)

Measurement units of the attribute.

```csharp
public static void SetUnits(this ComWrapper<ICamApiCustomAttributeWithValue> attr, string value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeWithValue](CAMAPI.CustomAttributes.ICamApiCustomAttributeWithValue.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributeWithValueHelper_SetVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeWithValue__System_Boolean_"></a> SetVisible\(ComWrapper<ICamApiCustomAttributeWithValue\>, bool\)

Visibility of the attribute for user.

```csharp
public static void SetVisible(this ComWrapper<ICamApiCustomAttributeWithValue> attr, bool value)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeWithValue](CAMAPI.CustomAttributes.ICamApiCustomAttributeWithValue.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributeWithValueHelper_TypeCategoryID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeWithValue__"></a> TypeCategoryID\(ComWrapper<ICamApiCustomAttributeWithValue\>\)

TypeID of parent category inside which the attribute should appear.

```csharp
public static Guid TypeCategoryID(this ComWrapper<ICamApiCustomAttributeWithValue> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeWithValue](CAMAPI.CustomAttributes.ICamApiCustomAttributeWithValue.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributeWithValueHelper_TypeID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeWithValue__"></a> TypeID\(ComWrapper<ICamApiCustomAttributeWithValue\>\)

Unique identifier of the attribute in a library of attributes.

```csharp
public static Guid TypeID(this ComWrapper<ICamApiCustomAttributeWithValue> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeWithValue](CAMAPI.CustomAttributes.ICamApiCustomAttributeWithValue.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributeWithValueHelper_Units_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeWithValue__"></a> Units\(ComWrapper<ICamApiCustomAttributeWithValue\>\)

Measurement units of the attribute.

```csharp
public static string Units(this ComWrapper<ICamApiCustomAttributeWithValue> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeWithValue](CAMAPI.CustomAttributes.ICamApiCustomAttributeWithValue.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributeWithValueHelper_ValueType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeWithValue__"></a> ValueType\(ComWrapper<ICamApiCustomAttributeWithValue\>\)

Type of value the attribute has.

```csharp
public static TCustomAttributeValueType ValueType(this ComWrapper<ICamApiCustomAttributeWithValue> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeWithValue](CAMAPI.CustomAttributes.ICamApiCustomAttributeWithValue.md)\>

#### Returns

 [TCustomAttributeValueType](CAMAPI.CustomAttributes.TCustomAttributeValueType.md)

### <a id="CAMAPI_DotnetHelper_CustomAttributeWithValueHelper_Visible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeWithValue__"></a> Visible\(ComWrapper<ICamApiCustomAttributeWithValue\>\)

Visibility of the attribute for user.

```csharp
public static bool Visible(this ComWrapper<ICamApiCustomAttributeWithValue> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeWithValue](CAMAPI.CustomAttributes.ICamApiCustomAttributeWithValue.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

