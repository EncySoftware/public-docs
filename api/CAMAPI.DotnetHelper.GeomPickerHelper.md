# <a id="CAMAPI_DotnetHelper_GeomPickerHelper"></a> Class GeomPickerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiGeomPicker](CAMAPI.GeomPicker.ICamApiGeomPicker.md)

```csharp
public static class GeomPickerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GeomPickerHelper](CAMAPI.DotnetHelper.GeomPickerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_GeomPickerHelper_ButtonCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomPicker_ICamApiGeomPicker__System_Int32_"></a> ButtonCaption\(ComWrapper<ICamApiGeomPicker\>, int\)

Caption of the button at the given index

```csharp
public static string ButtonCaption(this ComWrapper<ICamApiGeomPicker> pickerCom, int index)
```

#### Parameters

`pickerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeomPicker](CAMAPI.GeomPicker.ICamApiGeomPicker.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_GeomPickerHelper_ButtonCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomPicker_ICamApiGeomPicker__"></a> ButtonCount\(ComWrapper<ICamApiGeomPicker\>\)

Number of customizable buttons in the picker dialog

```csharp
public static int ButtonCount(this ComWrapper<ICamApiGeomPicker> pickerCom)
```

#### Parameters

`pickerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeomPicker](CAMAPI.GeomPicker.ICamApiGeomPicker.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_GeomPickerHelper_ButtonEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomPicker_ICamApiGeomPicker__System_Int32_"></a> ButtonEnabled\(ComWrapper<ICamApiGeomPicker\>, int\)

Whether the button at the given index is enabled

```csharp
public static bool ButtonEnabled(this ComWrapper<ICamApiGeomPicker> pickerCom, int index)
```

#### Parameters

`pickerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeomPicker](CAMAPI.GeomPicker.ICamApiGeomPicker.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GeomPickerHelper_ButtonHint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomPicker_ICamApiGeomPicker__System_Int32_"></a> ButtonHint\(ComWrapper<ICamApiGeomPicker\>, int\)

Hint (tooltip) of the button at the given index

```csharp
public static string ButtonHint(this ComWrapper<ICamApiGeomPicker> pickerCom, int index)
```

#### Parameters

`pickerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeomPicker](CAMAPI.GeomPicker.ICamApiGeomPicker.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_GeomPickerHelper_ButtonType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomPicker_ICamApiGeomPicker__System_Int32_"></a> ButtonType\(ComWrapper<ICamApiGeomPicker\>, int\)

Type (role) of the button at the given index

```csharp
public static TCamApiGeomPickerButton ButtonType(this ComWrapper<ICamApiGeomPicker> pickerCom, int index)
```

#### Parameters

`pickerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeomPicker](CAMAPI.GeomPicker.ICamApiGeomPicker.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TCamApiGeomPickerButton](CAMAPI.GeomPicker.TCamApiGeomPickerButton.md)

### <a id="CAMAPI_DotnetHelper_GeomPickerHelper_ButtonVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomPicker_ICamApiGeomPicker__System_Int32_"></a> ButtonVisible\(ComWrapper<ICamApiGeomPicker\>, int\)

Whether the button at the given index is visible

```csharp
public static bool ButtonVisible(this ComWrapper<ICamApiGeomPicker> pickerCom, int index)
```

#### Parameters

`pickerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeomPicker](CAMAPI.GeomPicker.ICamApiGeomPicker.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GeomPickerHelper_FindButton_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomPicker_ICamApiGeomPicker__CAMAPI_GeomPicker_TCamApiGeomPickerButton_"></a> FindButton\(ComWrapper<ICamApiGeomPicker\>, TCamApiGeomPickerButton\)

Index of the button with the given type, or -1 if not found

```csharp
public static int FindButton(this ComWrapper<ICamApiGeomPicker> pickerCom, TCamApiGeomPickerButton buttonType)
```

#### Parameters

`pickerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeomPicker](CAMAPI.GeomPicker.ICamApiGeomPicker.md)\>

`buttonType` [TCamApiGeomPickerButton](CAMAPI.GeomPicker.TCamApiGeomPickerButton.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_GeomPickerHelper_SetButtonCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomPicker_ICamApiGeomPicker__System_Int32_System_String_"></a> SetButtonCaption\(ComWrapper<ICamApiGeomPicker\>, int, string\)

Set the caption of the button at the given index (empty string keeps the default)

```csharp
public static void SetButtonCaption(this ComWrapper<ICamApiGeomPicker> pickerCom, int index, string value)
```

#### Parameters

`pickerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeomPicker](CAMAPI.GeomPicker.ICamApiGeomPicker.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_GeomPickerHelper_SetButtonCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomPicker_ICamApiGeomPicker__CAMAPI_GeomPicker_TCamApiGeomPickerButton_System_String_"></a> SetButtonCaption\(ComWrapper<ICamApiGeomPicker\>, TCamApiGeomPickerButton, string\)

Set the caption of the button with the given type (empty string keeps the default)

```csharp
public static void SetButtonCaption(this ComWrapper<ICamApiGeomPicker> pickerCom, TCamApiGeomPickerButton buttonType, string value)
```

#### Parameters

`pickerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeomPicker](CAMAPI.GeomPicker.ICamApiGeomPicker.md)\>

`buttonType` [TCamApiGeomPickerButton](CAMAPI.GeomPicker.TCamApiGeomPickerButton.md)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_GeomPickerHelper_SetButtonEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomPicker_ICamApiGeomPicker__System_Int32_System_Boolean_"></a> SetButtonEnabled\(ComWrapper<ICamApiGeomPicker\>, int, bool\)

Set whether the button at the given index is enabled

```csharp
public static void SetButtonEnabled(this ComWrapper<ICamApiGeomPicker> pickerCom, int index, bool value)
```

#### Parameters

`pickerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeomPicker](CAMAPI.GeomPicker.ICamApiGeomPicker.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GeomPickerHelper_SetButtonEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomPicker_ICamApiGeomPicker__CAMAPI_GeomPicker_TCamApiGeomPickerButton_System_Boolean_"></a> SetButtonEnabled\(ComWrapper<ICamApiGeomPicker\>, TCamApiGeomPickerButton, bool\)

Set whether the button with the given type is enabled

```csharp
public static void SetButtonEnabled(this ComWrapper<ICamApiGeomPicker> pickerCom, TCamApiGeomPickerButton buttonType, bool value)
```

#### Parameters

`pickerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeomPicker](CAMAPI.GeomPicker.ICamApiGeomPicker.md)\>

`buttonType` [TCamApiGeomPickerButton](CAMAPI.GeomPicker.TCamApiGeomPickerButton.md)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GeomPickerHelper_SetButtonHint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomPicker_ICamApiGeomPicker__System_Int32_System_String_"></a> SetButtonHint\(ComWrapper<ICamApiGeomPicker\>, int, string\)

Set the hint (tooltip) of the button at the given index (empty string keeps the default)

```csharp
public static void SetButtonHint(this ComWrapper<ICamApiGeomPicker> pickerCom, int index, string value)
```

#### Parameters

`pickerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeomPicker](CAMAPI.GeomPicker.ICamApiGeomPicker.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_GeomPickerHelper_SetButtonHint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomPicker_ICamApiGeomPicker__CAMAPI_GeomPicker_TCamApiGeomPickerButton_System_String_"></a> SetButtonHint\(ComWrapper<ICamApiGeomPicker\>, TCamApiGeomPickerButton, string\)

Set the hint (tooltip) of the button with the given type (empty string keeps the default)

```csharp
public static void SetButtonHint(this ComWrapper<ICamApiGeomPicker> pickerCom, TCamApiGeomPickerButton buttonType, string value)
```

#### Parameters

`pickerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeomPicker](CAMAPI.GeomPicker.ICamApiGeomPicker.md)\>

`buttonType` [TCamApiGeomPickerButton](CAMAPI.GeomPicker.TCamApiGeomPickerButton.md)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_GeomPickerHelper_SetButtonVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomPicker_ICamApiGeomPicker__System_Int32_System_Boolean_"></a> SetButtonVisible\(ComWrapper<ICamApiGeomPicker\>, int, bool\)

Set whether the button at the given index is visible

```csharp
public static void SetButtonVisible(this ComWrapper<ICamApiGeomPicker> pickerCom, int index, bool value)
```

#### Parameters

`pickerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeomPicker](CAMAPI.GeomPicker.ICamApiGeomPicker.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GeomPickerHelper_SetButtonVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomPicker_ICamApiGeomPicker__CAMAPI_GeomPicker_TCamApiGeomPickerButton_System_Boolean_"></a> SetButtonVisible\(ComWrapper<ICamApiGeomPicker\>, TCamApiGeomPickerButton, bool\)

Set whether the button with the given type is visible

```csharp
public static void SetButtonVisible(this ComWrapper<ICamApiGeomPicker> pickerCom, TCamApiGeomPickerButton buttonType, bool value)
```

#### Parameters

`pickerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeomPicker](CAMAPI.GeomPicker.ICamApiGeomPicker.md)\>

`buttonType` [TCamApiGeomPickerButton](CAMAPI.GeomPicker.TCamApiGeomPickerButton.md)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GeomPickerHelper_SetTitle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomPicker_ICamApiGeomPicker__System_String_"></a> SetTitle\(ComWrapper<ICamApiGeomPicker\>, string\)

Set the window title of the picker dialog (empty string keeps the default)

```csharp
public static void SetTitle(this ComWrapper<ICamApiGeomPicker> pickerCom, string value)
```

#### Parameters

`pickerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeomPicker](CAMAPI.GeomPicker.ICamApiGeomPicker.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_GeomPickerHelper_Title_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomPicker_ICamApiGeomPicker__"></a> Title\(ComWrapper<ICamApiGeomPicker\>\)

Window title of the picker dialog

```csharp
public static string Title(this ComWrapper<ICamApiGeomPicker> pickerCom)
```

#### Parameters

`pickerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeomPicker](CAMAPI.GeomPicker.ICamApiGeomPicker.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

