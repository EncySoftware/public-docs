# <a id="CAMAPI_DotnetHelper_AttributeFloatEnumValuesHelper"></a> Class AttributeFloatEnumValuesHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiAttributeFloatEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeFloatEnumValues.md)

```csharp
public static class AttributeFloatEnumValuesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[AttributeFloatEnumValuesHelper](CAMAPI.DotnetHelper.AttributeFloatEnumValuesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_AttributeFloatEnumValuesHelper_AddValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeFloatEnumValues__System_Double_System_String_"></a> AddValue\(ComWrapper<ICamApiAttributeFloatEnumValues\>, double, string\)

Add possible value to the list. Returns resulting index of the value in this list.

```csharp
public static int AddValue(this ComWrapper<ICamApiAttributeFloatEnumValues> enumVals, double value, string caption)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeFloatEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeFloatEnumValues.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_AttributeFloatEnumValuesHelper_Extendable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeFloatEnumValues__"></a> Extendable\(ComWrapper<ICamApiAttributeFloatEnumValues\>\)

Can user add its own values to the enum list or not.

```csharp
public static bool Extendable(this ComWrapper<ICamApiAttributeFloatEnumValues> enumVals)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeFloatEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeFloatEnumValues.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_AttributeFloatEnumValuesHelper_RemoveValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeFloatEnumValues__System_Int32_"></a> RemoveValue\(ComWrapper<ICamApiAttributeFloatEnumValues\>, int\)

Attempts to remove the ValueIndex item from the list. Returns True if success.

```csharp
public static bool RemoveValue(this ComWrapper<ICamApiAttributeFloatEnumValues> enumVals, int valueIndex)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeFloatEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeFloatEnumValues.md)\>

`valueIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_AttributeFloatEnumValuesHelper_SetExtendable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeFloatEnumValues__System_Boolean_"></a> SetExtendable\(ComWrapper<ICamApiAttributeFloatEnumValues\>, bool\)

Can user add its own values to the enum list or not.

```csharp
public static void SetExtendable(this ComWrapper<ICamApiAttributeFloatEnumValues> enumVals, bool value)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeFloatEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeFloatEnumValues.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_AttributeFloatEnumValuesHelper_SetValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeFloatEnumValues__System_Int32_System_Double_"></a> SetValue\(ComWrapper<ICamApiAttributeFloatEnumValues\>, int, double\)

Set the value by its index in the list.

```csharp
public static void SetValue(this ComWrapper<ICamApiAttributeFloatEnumValues> enumVals, int index, double value)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeFloatEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeFloatEnumValues.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_AttributeFloatEnumValuesHelper_SetValueCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeFloatEnumValues__System_Int32_System_String_"></a> SetValueCaption\(ComWrapper<ICamApiAttributeFloatEnumValues\>, int, string\)

Returns the value caption visible to user by its index in the list.

```csharp
public static void SetValueCaption(this ComWrapper<ICamApiAttributeFloatEnumValues> enumVals, int index, string value)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeFloatEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeFloatEnumValues.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_AttributeFloatEnumValuesHelper_Value_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeFloatEnumValues__System_Int32_"></a> Value\(ComWrapper<ICamApiAttributeFloatEnumValues\>, int\)

Returns the value by its index in the list.

```csharp
public static double Value(this ComWrapper<ICamApiAttributeFloatEnumValues> enumVals, int index)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeFloatEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeFloatEnumValues.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_AttributeFloatEnumValuesHelper_ValueCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeFloatEnumValues__System_Int32_"></a> ValueCaption\(ComWrapper<ICamApiAttributeFloatEnumValues\>, int\)

Returns the value caption visible to user by its index in the list.

```csharp
public static string ValueCaption(this ComWrapper<ICamApiAttributeFloatEnumValues> enumVals, int index)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeFloatEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeFloatEnumValues.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_AttributeFloatEnumValuesHelper_ValuesCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiAttributeFloatEnumValues__"></a> ValuesCount\(ComWrapper<ICamApiAttributeFloatEnumValues\>\)

Count of enum values in the list.

```csharp
public static int ValuesCount(this ComWrapper<ICamApiAttributeFloatEnumValues> enumVals)
```

#### Parameters

`enumVals` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAttributeFloatEnumValues](CAMAPI.CustomAttributes.ICamApiAttributeFloatEnumValues.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

