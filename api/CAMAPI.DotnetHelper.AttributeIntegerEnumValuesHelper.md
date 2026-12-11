# <a id="CAMAPI_DotnetHelper_AttributeIntegerEnumValuesHelper"></a> Class AttributeIntegerEnumValuesHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiAttributeIntegerEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeIntegerEnumValues.md)

```csharp
public static class AttributeIntegerEnumValuesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[AttributeIntegerEnumValuesHelper](CAMAPI.DotnetHelper.AttributeIntegerEnumValuesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_AttributeIntegerEnumValuesHelper_AddValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeIntegerEnumValues__System_Int32_System_String_"></a> AddValue\(ComWrapper<ICamApiAttributeIntegerEnumValues\>, int, string\)

Add possible value to the list. Returns resulting index of the value in this list.

```csharp
public static int AddValue(this ComWrapper<ICamApiAttributeIntegerEnumValues> enumVals, int value, string caption)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeIntegerEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeIntegerEnumValues.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_AttributeIntegerEnumValuesHelper_Extendable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeIntegerEnumValues__"></a> Extendable\(ComWrapper<ICamApiAttributeIntegerEnumValues\>\)

Can user add its own values to the enum list or not.

```csharp
public static bool Extendable(this ComWrapper<ICamApiAttributeIntegerEnumValues> enumVals)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeIntegerEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeIntegerEnumValues.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_AttributeIntegerEnumValuesHelper_RemoveValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeIntegerEnumValues__System_Int32_"></a> RemoveValue\(ComWrapper<ICamApiAttributeIntegerEnumValues\>, int\)

Attempts to remove the ValueIndex item from the list. Returns True if success.

```csharp
public static bool RemoveValue(this ComWrapper<ICamApiAttributeIntegerEnumValues> enumVals, int valueIndex)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeIntegerEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeIntegerEnumValues.md)\>

`valueIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_AttributeIntegerEnumValuesHelper_SetExtendable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeIntegerEnumValues__System_Boolean_"></a> SetExtendable\(ComWrapper<ICamApiAttributeIntegerEnumValues\>, bool\)

Can user add its own values to the enum list or not.

```csharp
public static void SetExtendable(this ComWrapper<ICamApiAttributeIntegerEnumValues> enumVals, bool value)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeIntegerEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeIntegerEnumValues.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_AttributeIntegerEnumValuesHelper_SetValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeIntegerEnumValues__System_Int32_System_Int32_"></a> SetValue\(ComWrapper<ICamApiAttributeIntegerEnumValues\>, int, int\)

Returns the value by its index in the list.

```csharp
public static void SetValue(this ComWrapper<ICamApiAttributeIntegerEnumValues> enumVals, int index, int value)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeIntegerEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeIntegerEnumValues.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_AttributeIntegerEnumValuesHelper_SetValueCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeIntegerEnumValues__System_Int32_System_String_"></a> SetValueCaption\(ComWrapper<ICamApiAttributeIntegerEnumValues\>, int, string\)

Returns the value caption visible to user by its index in the list.

```csharp
public static void SetValueCaption(this ComWrapper<ICamApiAttributeIntegerEnumValues> enumVals, int index, string value)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeIntegerEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeIntegerEnumValues.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_AttributeIntegerEnumValuesHelper_Value_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeIntegerEnumValues__System_Int32_"></a> Value\(ComWrapper<ICamApiAttributeIntegerEnumValues\>, int\)

Returns the value by its index in the list.

```csharp
public static int Value(this ComWrapper<ICamApiAttributeIntegerEnumValues> enumVals, int index)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeIntegerEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeIntegerEnumValues.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_AttributeIntegerEnumValuesHelper_ValueCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeIntegerEnumValues__System_Int32_"></a> ValueCaption\(ComWrapper<ICamApiAttributeIntegerEnumValues\>, int\)

Returns the value caption visible to user by its index in the list.

```csharp
public static string ValueCaption(this ComWrapper<ICamApiAttributeIntegerEnumValues> enumVals, int index)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeIntegerEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeIntegerEnumValues.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_AttributeIntegerEnumValuesHelper_ValuesCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeIntegerEnumValues__"></a> ValuesCount\(ComWrapper<ICamApiAttributeIntegerEnumValues\>\)

Count of enum values in the list.

```csharp
public static int ValuesCount(this ComWrapper<ICamApiAttributeIntegerEnumValues> enumVals)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeIntegerEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeIntegerEnumValues.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

