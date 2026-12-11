# <a id="STCustomPropTypes_IST_CustomEnumIndexedPropHelper"></a> Interface IST\_CustomEnumIndexedPropHelper

Namespace: [STCustomPropTypes](STCustomPropTypes.md)  
Assembly: STCustomPropTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("2915800B-FEBA-4CCA-86A7-614DBAA408A3")]
public interface IST_CustomEnumIndexedPropHelper : IST_AbstractPropHelper, IST_CustomProp
```

#### Implements

[IST\_AbstractPropHelper](STCustomPropTypes.IST\_AbstractPropHelper.md), 
[IST\_CustomProp](STCustomPropTypes.IST\_CustomProp.md)

## Properties

### <a id="STCustomPropTypes_IST_CustomEnumIndexedPropHelper_ButtonDisplayName_System_Int32_"></a> ButtonDisplayName\[int\]

```csharp
string ButtonDisplayName[int i] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomEnumIndexedPropHelper_ButtonHelpText_System_Int32_"></a> ButtonHelpText\[int\]

```csharp
string ButtonHelpText[int i] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomEnumIndexedPropHelper_ButtonIconPath_System_Int32_"></a> ButtonIconPath\[int\]

```csharp
string ButtonIconPath[int i] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomEnumIndexedPropHelper_ButtonMode_System_Int32_"></a> ButtonMode\[int\]

```csharp
TCustomPropButtonState ButtonMode[int i] { get; set; }
```

#### Property Value

 [TCustomPropButtonState](STCustomPropTypes.TCustomPropButtonState.md)

### <a id="STCustomPropTypes_IST_CustomEnumIndexedPropHelper_ButtonQuantity"></a> ButtonQuantity

```csharp
int ButtonQuantity { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STCustomPropTypes_IST_CustomEnumIndexedPropHelper_Caption"></a> Caption

```csharp
string Caption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomEnumIndexedPropHelper_ClickAction_System_Int32_"></a> ClickAction\[int\]

```csharp
IButtonClickAction ClickAction[int i] { get; set; }
```

#### Property Value

 [IButtonClickAction](STCustomPropTypes.IButtonClickAction.md)

### <a id="STCustomPropTypes_IST_CustomEnumIndexedPropHelper_EnabledGetter"></a> EnabledGetter

```csharp
IBooleanValueGetter EnabledGetter { get; set; }
```

#### Property Value

 [IBooleanValueGetter](STCustomPropTypes.IBooleanValueGetter.md)

### <a id="STCustomPropTypes_IST_CustomEnumIndexedPropHelper_HasHint"></a> HasHint

```csharp
bool HasHint { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STCustomPropTypes_IST_CustomEnumIndexedPropHelper_Hint"></a> Hint

```csharp
string Hint { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomEnumIndexedPropHelper_IconFile"></a> IconFile

```csharp
string IconFile { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomEnumIndexedPropHelper_IsStructural"></a> IsStructural

```csharp
IBooleanValueGetter IsStructural { get; set; }
```

#### Property Value

 [IBooleanValueGetter](STCustomPropTypes.IBooleanValueGetter.md)

### <a id="STCustomPropTypes_IST_CustomEnumIndexedPropHelper_PropID"></a> PropID

```csharp
string PropID { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomEnumIndexedPropHelper_PropIsExpandedGetter"></a> PropIsExpandedGetter

```csharp
IBooleanValueGetter PropIsExpandedGetter { get; set; }
```

#### Property Value

 [IBooleanValueGetter](STCustomPropTypes.IBooleanValueGetter.md)

### <a id="STCustomPropTypes_IST_CustomEnumIndexedPropHelper_PropIsExpandedSetter"></a> PropIsExpandedSetter

```csharp
IBooleanValueSetter PropIsExpandedSetter { get; set; }
```

#### Property Value

 [IBooleanValueSetter](STCustomPropTypes.IBooleanValueSetter.md)

### <a id="STCustomPropTypes_IST_CustomEnumIndexedPropHelper_PropType"></a> PropType

```csharp
TCustomPropType PropType { get; }
```

#### Property Value

 [TCustomPropType](STCustomPropTypes.TCustomPropType.md)

### <a id="STCustomPropTypes_IST_CustomEnumIndexedPropHelper_RestoreValueProc"></a> RestoreValueProc

```csharp
IST_CustomPropDefaultable RestoreValueProc { get; set; }
```

#### Property Value

 [IST\_CustomPropDefaultable](STCustomPropTypes.IST\_CustomPropDefaultable.md)

### <a id="STCustomPropTypes_IST_CustomEnumIndexedPropHelper_UnitsStr"></a> UnitsStr

```csharp
string UnitsStr { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomEnumIndexedPropHelper_ValueGetter"></a> ValueGetter

```csharp
IIntegerValueGetter ValueGetter { get; set; }
```

#### Property Value

 [IIntegerValueGetter](STCustomPropTypes.IIntegerValueGetter.md)

### <a id="STCustomPropTypes_IST_CustomEnumIndexedPropHelper_ValueSetter"></a> ValueSetter

```csharp
IIntegerValueSetter ValueSetter { get; set; }
```

#### Property Value

 [IIntegerValueSetter](STCustomPropTypes.IIntegerValueSetter.md)

### <a id="STCustomPropTypes_IST_CustomEnumIndexedPropHelper_Visible"></a> Visible

```csharp
IBooleanValueGetter Visible { get; set; }
```

#### Property Value

 [IBooleanValueGetter](STCustomPropTypes.IBooleanValueGetter.md)

## Methods

### <a id="STCustomPropTypes_IST_CustomEnumIndexedPropHelper_Add_System_String_System_String_"></a> Add\(string, string\)

```csharp
void Add(string Caption, string icon)
```

#### Parameters

`Caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`icon` [string](https://learn.microsoft.com/dotnet/api/system.string)

