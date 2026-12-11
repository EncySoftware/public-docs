# <a id="CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator"></a> Class SimplePropIterator

Namespace: [CAMAPI.UIDialogs.DotnetHelper](CAMAPI.UIDialogs.DotnetHelper.md)  
Assembly: CAMAPI.UIDialogs.DotnetHelper.dll  

Object to iterate over properties in inspector. It also inherits from [IST\_CustomPropIterator](STCustomPropTypes.IST_CustomPropIterator.md),
because we create it from extension manager

```csharp
public class SimplePropIterator : IST_SimplePropIterator, IDisposable
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SimplePropIterator](CAMAPI.UIDialogs.DotnetHelper.SimplePropIterator.md)

#### Implements

[IST\_SimplePropIterator](STCustomPropTypes.IST_SimplePropIterator.md), 
[IDisposable](https://learn.microsoft.com/dotnet/api/system.idisposable)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator__ctor"></a> SimplePropIterator\(\)

External constructor, used to create new object

```csharp
public SimplePropIterator()
```

## Properties

### <a id="CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator_Iterator"></a> Iterator

Object we are wrapping

```csharp
public ComWrapper<IST_SimplePropIterator> Iterator { get; }
```

#### Property Value

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IST\_SimplePropIterator](STCustomPropTypes.IST_SimplePropIterator.md)\>

### <a id="CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator_Prop"></a> Prop

The property this object adds children to; null for the root

```csharp
public IST_AbstractPropHelper? Prop { get; }
```

#### Property Value

 [IST\_AbstractPropHelper](STCustomPropTypes.IST_AbstractPropHelper.md)?

## Methods

### <a id="CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator_AddBooleanProp_System_String_CAMAPI_UIDialogs_DotnetHelper_OnGetBooleanValue_CAMAPI_UIDialogs_DotnetHelper_OnSetBooleanValue_"></a> AddBooleanProp\(string, OnGetBooleanValue, OnSetBooleanValue\)

Add child boolean property to inspector

```csharp
public SimplePropIterator AddBooleanProp(string caption, OnGetBooleanValue onGetBooleanValue, OnSetBooleanValue onSetBooleanValue)
```

#### Parameters

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`onGetBooleanValue` [OnGetBooleanValue](CAMAPI.UIDialogs.DotnetHelper.OnGetBooleanValue.md)

`onSetBooleanValue` [OnSetBooleanValue](CAMAPI.UIDialogs.DotnetHelper.OnSetBooleanValue.md)

#### Returns

 [SimplePropIterator](CAMAPI.UIDialogs.DotnetHelper.SimplePropIterator.md)

Index of item, injected into inspector

### <a id="CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator_AddButton_System_String_System_String_System_String_CAMAPI_UIDialogs_DotnetHelper_OnButtonClickAction_STCustomPropTypes_TCustomPropButtonState_"></a> AddButton\(string, string, string, OnButtonClickAction, TCustomPropButtonState\)

Adds an action button to the row of the property. The inspector reads the properties again after a click,
so the action may change values and the state of the buttons

```csharp
public int AddButton(string caption, string iconFile, string hint, OnButtonClickAction onClick, TCustomPropButtonState state = TCustomPropButtonState.cpbsClickable)
```

#### Parameters

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

Text of the button; may be empty when there is an icon

`iconFile` [string](https://learn.microsoft.com/dotnet/api/system.string)

Path to a PNG file, or empty

`hint` [string](https://learn.microsoft.com/dotnet/api/system.string)

Hint of the button

`onClick` [OnButtonClickAction](CAMAPI.UIDialogs.DotnetHelper.OnButtonClickAction.md)

Runs on the CAM main thread

`state` [TCustomPropButtonState](STCustomPropTypes.TCustomPropButtonState.md)

Clickable, disabled, or a toggle that is off or on

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

Index of the button, for [SetButtonState(int, TCustomPropButtonState)](CAMAPI.UIDialogs.DotnetHelper.SimplePropIterator.md#CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator_SetButtonState_System_Int32_STCustomPropTypes_TCustomPropButtonState_)

### <a id="CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator_AddComplexProp_System_String_"></a> AddComplexProp\(string\)

Add empty property to inspector, which will be group for other properties

```csharp
public SimplePropIterator AddComplexProp(string caption)
```

#### Parameters

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [SimplePropIterator](CAMAPI.UIDialogs.DotnetHelper.SimplePropIterator.md)

Index of item, injected into inspector

### <a id="CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator_AddDoubleProp_System_String_CAMAPI_UIDialogs_DotnetHelper_OnGetDoubleValue_CAMAPI_UIDialogs_DotnetHelper_OnSetDoubleValue_"></a> AddDoubleProp\(string, OnGetDoubleValue, OnSetDoubleValue\)

Add child double property to inspector

```csharp
public SimplePropIterator AddDoubleProp(string caption, OnGetDoubleValue onGetDoubleValue, OnSetDoubleValue onSetDoubleValue)
```

#### Parameters

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`onGetDoubleValue` [OnGetDoubleValue](CAMAPI.UIDialogs.DotnetHelper.OnGetDoubleValue.md)

`onSetDoubleValue` [OnSetDoubleValue](CAMAPI.UIDialogs.DotnetHelper.OnSetDoubleValue.md)

#### Returns

 [SimplePropIterator](CAMAPI.UIDialogs.DotnetHelper.SimplePropIterator.md)

Index of item, injected into inspector

### <a id="CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator_AddEnumIdProp_System_String_CAMAPI_UIDialogs_DotnetHelper_OnGetStringValue_CAMAPI_UIDialogs_DotnetHelper_OnSetStringValue_CAMAPI_UIDialogs_DotnetHelper_GetEnumValues_"></a> AddEnumIdProp\(string, OnGetStringValue, OnSetStringValue, GetEnumValues\)

Add enum property to inspector, where chosen value return specified value. Values don't have icons

```csharp
public SimplePropIterator AddEnumIdProp(string caption, OnGetStringValue onGetStringValue, OnSetStringValue onSetStringValue, GetEnumValues getValues)
```

#### Parameters

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

Caption of the property

`onGetStringValue` [OnGetStringValue](CAMAPI.UIDialogs.DotnetHelper.OnGetStringValue.md)

Delegate to get choosen value

`onSetStringValue` [OnSetStringValue](CAMAPI.UIDialogs.DotnetHelper.OnSetStringValue.md)

Delegate to set choosen value

`getValues` [GetEnumValues](CAMAPI.UIDialogs.DotnetHelper.GetEnumValues.md)

Delegate to get gist of values to add

#### Returns

 [SimplePropIterator](CAMAPI.UIDialogs.DotnetHelper.SimplePropIterator.md)

Index of item, injected into inspector

### <a id="CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator_AddEnumIdProp_System_String_CAMAPI_UIDialogs_DotnetHelper_OnGetStringValue_CAMAPI_UIDialogs_DotnetHelper_OnSetStringValue_System_Collections_Generic_KeyValuePair_System_String_System_String____"></a> AddEnumIdProp\(string, OnGetStringValue, OnSetStringValue, params KeyValuePair<string, string\>\[\]\)

Add enum property to inspector, where chosen value return specified value. Values don't have icons

```csharp
public SimplePropIterator AddEnumIdProp(string caption, OnGetStringValue onGetStringValue, OnSetStringValue onSetStringValue, params KeyValuePair<string, string>[] values)
```

#### Parameters

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

Caption of the property

`onGetStringValue` [OnGetStringValue](CAMAPI.UIDialogs.DotnetHelper.OnGetStringValue.md)

Delegate to get choosen value

`onSetStringValue` [OnSetStringValue](CAMAPI.UIDialogs.DotnetHelper.OnSetStringValue.md)

Delegate to set choosen value

`values` [KeyValuePair](https://learn.microsoft.com/dotnet/api/system.collections.generic.keyvaluepair\-2)<[string](https://learn.microsoft.com/dotnet/api/system.string), [string](https://learn.microsoft.com/dotnet/api/system.string)\>\[\]

Values to add (key - stored, value - caption)

#### Returns

 [SimplePropIterator](CAMAPI.UIDialogs.DotnetHelper.SimplePropIterator.md)

Index of item, injected into inspector

### <a id="CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator_AddEnumIndexedProp_System_String_CAMAPI_UIDialogs_DotnetHelper_OnGetIntegerValue_CAMAPI_UIDialogs_DotnetHelper_OnSetIntegerValue_CAMAPI_UIDialogs_DotnetHelper_GetEnumIndexedValues_"></a> AddEnumIndexedProp\(string, OnGetIntegerValue, OnSetIntegerValue, GetEnumIndexedValues\)

Add enum property to inspector, where chosen value returns its index. Values have icons

```csharp
public SimplePropIterator AddEnumIndexedProp(string caption, OnGetIntegerValue onGetIntegerValue, OnSetIntegerValue onSetIntegerValue, GetEnumIndexedValues getValues)
```

#### Parameters

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

Caption of the property

`onGetIntegerValue` [OnGetIntegerValue](CAMAPI.UIDialogs.DotnetHelper.OnGetIntegerValue.md)

Delegate to get integer value

`onSetIntegerValue` [OnSetIntegerValue](CAMAPI.UIDialogs.DotnetHelper.OnSetIntegerValue.md)

Delegate to set integer value

`getValues` [GetEnumIndexedValues](CAMAPI.UIDialogs.DotnetHelper.GetEnumIndexedValues.md)

Delegate to get gist of values to add

#### Returns

 [SimplePropIterator](CAMAPI.UIDialogs.DotnetHelper.SimplePropIterator.md)

Index of item, injected into inspector

### <a id="CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator_AddEnumIndexedProp_System_String_CAMAPI_UIDialogs_DotnetHelper_OnGetIntegerValue_CAMAPI_UIDialogs_DotnetHelper_OnSetIntegerValue_System_String___"></a> AddEnumIndexedProp\(string, OnGetIntegerValue, OnSetIntegerValue, params string\[\]\)

Add enum property to inspector, where chosen value returns its index. Values have icons

```csharp
public SimplePropIterator AddEnumIndexedProp(string caption, OnGetIntegerValue onGetIntegerValue, OnSetIntegerValue onSetIntegerValue, params string[] values)
```

#### Parameters

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

Caption of the property

`onGetIntegerValue` [OnGetIntegerValue](CAMAPI.UIDialogs.DotnetHelper.OnGetIntegerValue.md)

Delegate to get integer value

`onSetIntegerValue` [OnSetIntegerValue](CAMAPI.UIDialogs.DotnetHelper.OnSetIntegerValue.md)

Delegate to set integer value

`values` [string](https://learn.microsoft.com/dotnet/api/system.string)\[\]

Values to add

#### Returns

 [SimplePropIterator](CAMAPI.UIDialogs.DotnetHelper.SimplePropIterator.md)

Index of item, injected into inspector

### <a id="CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator_AddIntegerProp_System_String_CAMAPI_UIDialogs_DotnetHelper_OnGetIntegerValue_CAMAPI_UIDialogs_DotnetHelper_OnSetIntegerValue_"></a> AddIntegerProp\(string, OnGetIntegerValue, OnSetIntegerValue\)

Add child double property to inspector

```csharp
public SimplePropIterator AddIntegerProp(string caption, OnGetIntegerValue onGetIntegerValue, OnSetIntegerValue onSetIntegerValue)
```

#### Parameters

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`onGetIntegerValue` [OnGetIntegerValue](CAMAPI.UIDialogs.DotnetHelper.OnGetIntegerValue.md)

`onSetIntegerValue` [OnSetIntegerValue](CAMAPI.UIDialogs.DotnetHelper.OnSetIntegerValue.md)

#### Returns

 [SimplePropIterator](CAMAPI.UIDialogs.DotnetHelper.SimplePropIterator.md)

Index of item, injected into inspector

### <a id="CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator_AddNewProp_STCustomPropTypes_IST_CustomProp_System_Int32_"></a> AddNewProp\(IST\_CustomProp, int\)

Add child property to inspector, if it was created outside of this class

```csharp
public int AddNewProp(IST_CustomProp property, int parentIndex)
```

#### Parameters

`property` [IST\_CustomProp](STCustomPropTypes.IST_CustomProp.md)

`parentIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator_AddStringProp_System_String_CAMAPI_UIDialogs_DotnetHelper_OnGetStringValue_CAMAPI_UIDialogs_DotnetHelper_OnSetStringValue_"></a> AddStringProp\(string, OnGetStringValue, OnSetStringValue\)

Add child string property to inspector

```csharp
public SimplePropIterator AddStringProp(string caption, OnGetStringValue onGetStringValue, OnSetStringValue onSetStringValue)
```

#### Parameters

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`onGetStringValue` [OnGetStringValue](CAMAPI.UIDialogs.DotnetHelper.OnGetStringValue.md)

`onSetStringValue` [OnSetStringValue](CAMAPI.UIDialogs.DotnetHelper.OnSetStringValue.md)

#### Returns

 [SimplePropIterator](CAMAPI.UIDialogs.DotnetHelper.SimplePropIterator.md)

Index of item, injected into inspector

### <a id="CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator_Dispose"></a> Dispose\(\)

Release COM objects. Call it on the root only

```csharp
public void Dispose()
```

### <a id="CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator_MoveToRoot"></a> MoveToRoot\(\)

```csharp
public bool MoveToRoot()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator_SetButtonState_System_Int32_STCustomPropTypes_TCustomPropButtonState_"></a> SetButtonState\(int, TCustomPropButtonState\)

Makes the button clickable or disabled, or turns a toggle button off or on

```csharp
public void SetButtonState(int index, TCustomPropButtonState state)
```

#### Parameters

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`state` [TCustomPropButtonState](STCustomPropTypes.TCustomPropButtonState.md)

### <a id="CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator_WithHint_System_String_"></a> WithHint\(string\)

Hint shown when the mouse rests on the row of the property

```csharp
public SimplePropIterator WithHint(string hint)
```

#### Parameters

`hint` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [SimplePropIterator](CAMAPI.UIDialogs.DotnetHelper.SimplePropIterator.md)

This object, to continue setting the property

### <a id="CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator_WithIcon_System_String_"></a> WithIcon\(string\)

Icon of the row of the property: path to a PNG file

```csharp
public SimplePropIterator WithIcon(string iconFile)
```

#### Parameters

`iconFile` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [SimplePropIterator](CAMAPI.UIDialogs.DotnetHelper.SimplePropIterator.md)

This object, to continue setting the property

### <a id="CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator_WithReadOnly_CAMAPI_UIDialogs_DotnetHelper_OnGetBooleanValue_"></a> WithReadOnly\(OnGetBooleanValue\)

The value of the property is shown but cannot be edited while <code class="paramref">isReadOnly</code> returns true

```csharp
public SimplePropIterator WithReadOnly(OnGetBooleanValue isReadOnly)
```

#### Parameters

`isReadOnly` [OnGetBooleanValue](CAMAPI.UIDialogs.DotnetHelper.OnGetBooleanValue.md)

#### Returns

 [SimplePropIterator](CAMAPI.UIDialogs.DotnetHelper.SimplePropIterator.md)

This object, to continue setting the property

### <a id="CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator_WithUnits_System_String_"></a> WithUnits\(string\)

Units shown after the value of the property, e.g. "mm"

```csharp
public SimplePropIterator WithUnits(string units)
```

#### Parameters

`units` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [SimplePropIterator](CAMAPI.UIDialogs.DotnetHelper.SimplePropIterator.md)

This object, to continue setting the property

