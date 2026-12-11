# <a id="CAMAPI_DotnetHelper_AttributeStringEnumValuesHelper"></a> Class AttributeStringEnumValuesHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiAttributeStringEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeStringEnumValues.md)

```csharp
public static class AttributeStringEnumValuesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[AttributeStringEnumValuesHelper](CAMAPI.DotnetHelper.AttributeStringEnumValuesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_AttributeStringEnumValuesHelper_AddValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeStringEnumValues__System_String_System_String_"></a> AddValue\(ComWrapper<ICamApiAttributeStringEnumValues\>, string, string\)

Add possible value to the list. Returns resulting index of the value in this list.

```csharp
public static int AddValue(this ComWrapper<ICamApiAttributeStringEnumValues> enumVals, string value, string caption)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeStringEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeStringEnumValues.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_AttributeStringEnumValuesHelper_Extendable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeStringEnumValues__"></a> Extendable\(ComWrapper<ICamApiAttributeStringEnumValues\>\)

Can user add its own values to the enum list or not.

```csharp
public static bool Extendable(this ComWrapper<ICamApiAttributeStringEnumValues> enumVals)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeStringEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeStringEnumValues.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_AttributeStringEnumValuesHelper_RemoveValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeStringEnumValues__System_Int32_"></a> RemoveValue\(ComWrapper<ICamApiAttributeStringEnumValues\>, int\)

Attempts to remove the ValueIndex item from the list. Returns True if success.

```csharp
public static bool RemoveValue(this ComWrapper<ICamApiAttributeStringEnumValues> enumVals, int valueIndex)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeStringEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeStringEnumValues.md)\>

`valueIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_AttributeStringEnumValuesHelper_SetExtendable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeStringEnumValues__System_Boolean_"></a> SetExtendable\(ComWrapper<ICamApiAttributeStringEnumValues\>, bool\)

Can user add its own values to the enum list or not.

```csharp
public static void SetExtendable(this ComWrapper<ICamApiAttributeStringEnumValues> enumVals, bool value)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeStringEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeStringEnumValues.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_AttributeStringEnumValuesHelper_SetValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeStringEnumValues__System_Int32_System_String_"></a> SetValue\(ComWrapper<ICamApiAttributeStringEnumValues\>, int, string\)

Returns the value by its index in the list.

```csharp
public static void SetValue(this ComWrapper<ICamApiAttributeStringEnumValues> enumVals, int index, string value)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeStringEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeStringEnumValues.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_AttributeStringEnumValuesHelper_SetValueCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeStringEnumValues__System_Int32_System_String_"></a> SetValueCaption\(ComWrapper<ICamApiAttributeStringEnumValues\>, int, string\)

Returns the value caption visible to user by its index in the list.

```csharp
public static void SetValueCaption(this ComWrapper<ICamApiAttributeStringEnumValues> enumVals, int index, string value)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeStringEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeStringEnumValues.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_AttributeStringEnumValuesHelper_Value_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeStringEnumValues__System_Int32_"></a> Value\(ComWrapper<ICamApiAttributeStringEnumValues\>, int\)

Returns the value by its index in the list.

```csharp
public static string Value(this ComWrapper<ICamApiAttributeStringEnumValues> enumVals, int index)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeStringEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeStringEnumValues.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_AttributeStringEnumValuesHelper_ValueCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeStringEnumValues__System_Int32_"></a> ValueCaption\(ComWrapper<ICamApiAttributeStringEnumValues\>, int\)

Returns the value caption visible to user by its index in the list.

```csharp
public static string ValueCaption(this ComWrapper<ICamApiAttributeStringEnumValues> enumVals, int index)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeStringEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeStringEnumValues.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_AttributeStringEnumValuesHelper_ValuesCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeStringEnumValues__"></a> ValuesCount\(ComWrapper<ICamApiAttributeStringEnumValues\>\)

Count of enum values in the list.

```csharp
public static int ValuesCount(this ComWrapper<ICamApiAttributeStringEnumValues> enumVals)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeStringEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeStringEnumValues.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

