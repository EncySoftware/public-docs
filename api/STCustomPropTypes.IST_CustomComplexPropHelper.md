# <a id="STCustomPropTypes_IST_CustomComplexPropHelper"></a> Interface IST\_CustomComplexPropHelper

Namespace: [STCustomPropTypes](STCustomPropTypes.md)  
Assembly: STCustomPropTypes.dll  

```csharp
[Guid("E640A35A-EF23-4218-A249-146382D91978")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IST_CustomComplexPropHelper : IST_AbstractPropHelper, IST_CustomProp
```

#### Implements

[IST\_AbstractPropHelper](STCustomPropTypes.IST\_AbstractPropHelper.md), 
[IST\_CustomProp](STCustomPropTypes.IST\_CustomProp.md)

## Properties

### <a id="STCustomPropTypes_IST_CustomComplexPropHelper_ButtonDisplayName_System_Int32_"></a> ButtonDisplayName\[int\]

```csharp
string ButtonDisplayName[int i] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomComplexPropHelper_ButtonHelpText_System_Int32_"></a> ButtonHelpText\[int\]

```csharp
string ButtonHelpText[int i] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomComplexPropHelper_ButtonIconPath_System_Int32_"></a> ButtonIconPath\[int\]

```csharp
string ButtonIconPath[int i] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomComplexPropHelper_ButtonMode_System_Int32_"></a> ButtonMode\[int\]

```csharp
TCustomPropButtonState ButtonMode[int i] { get; set; }
```

#### Property Value

 [TCustomPropButtonState](STCustomPropTypes.TCustomPropButtonState.md)

### <a id="STCustomPropTypes_IST_CustomComplexPropHelper_ButtonQuantity"></a> ButtonQuantity

```csharp
int ButtonQuantity { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STCustomPropTypes_IST_CustomComplexPropHelper_Caption"></a> Caption

```csharp
string Caption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomComplexPropHelper_ClickAction_System_Int32_"></a> ClickAction\[int\]

```csharp
IButtonClickAction ClickAction[int i] { get; set; }
```

#### Property Value

 [IButtonClickAction](STCustomPropTypes.IButtonClickAction.md)

### <a id="STCustomPropTypes_IST_CustomComplexPropHelper_EnabledGetter"></a> EnabledGetter

```csharp
IBooleanValueGetter EnabledGetter { get; set; }
```

#### Property Value

 [IBooleanValueGetter](STCustomPropTypes.IBooleanValueGetter.md)

### <a id="STCustomPropTypes_IST_CustomComplexPropHelper_HasHint"></a> HasHint

```csharp
bool HasHint { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STCustomPropTypes_IST_CustomComplexPropHelper_Hint"></a> Hint

```csharp
string Hint { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomComplexPropHelper_IconFile"></a> IconFile

```csharp
string IconFile { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomComplexPropHelper_IsStructural"></a> IsStructural

```csharp
IBooleanValueGetter IsStructural { get; set; }
```

#### Property Value

 [IBooleanValueGetter](STCustomPropTypes.IBooleanValueGetter.md)

### <a id="STCustomPropTypes_IST_CustomComplexPropHelper_PropID"></a> PropID

```csharp
string PropID { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomComplexPropHelper_PropIsExpandedGetter"></a> PropIsExpandedGetter

```csharp
IBooleanValueGetter PropIsExpandedGetter { get; set; }
```

#### Property Value

 [IBooleanValueGetter](STCustomPropTypes.IBooleanValueGetter.md)

### <a id="STCustomPropTypes_IST_CustomComplexPropHelper_PropIsExpandedSetter"></a> PropIsExpandedSetter

```csharp
IBooleanValueSetter PropIsExpandedSetter { get; set; }
```

#### Property Value

 [IBooleanValueSetter](STCustomPropTypes.IBooleanValueSetter.md)

### <a id="STCustomPropTypes_IST_CustomComplexPropHelper_PropType"></a> PropType

```csharp
TCustomPropType PropType { get; }
```

#### Property Value

 [TCustomPropType](STCustomPropTypes.TCustomPropType.md)

### <a id="STCustomPropTypes_IST_CustomComplexPropHelper_RestoreValueProc"></a> RestoreValueProc

```csharp
IST_CustomPropDefaultable RestoreValueProc { get; set; }
```

#### Property Value

 [IST\_CustomPropDefaultable](STCustomPropTypes.IST\_CustomPropDefaultable.md)

### <a id="STCustomPropTypes_IST_CustomComplexPropHelper_TextGetter"></a> TextGetter

```csharp
IStringValueGetter TextGetter { get; set; }
```

#### Property Value

 [IStringValueGetter](STCustomPropTypes.IStringValueGetter.md)

### <a id="STCustomPropTypes_IST_CustomComplexPropHelper_TextSetter"></a> TextSetter

```csharp
IStringValueSetter TextSetter { get; set; }
```

#### Property Value

 [IStringValueSetter](STCustomPropTypes.IStringValueSetter.md)

### <a id="STCustomPropTypes_IST_CustomComplexPropHelper_UnitsStr"></a> UnitsStr

```csharp
string UnitsStr { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomComplexPropHelper_Visible"></a> Visible

```csharp
IBooleanValueGetter Visible { get; set; }
```

#### Property Value

 [IBooleanValueGetter](STCustomPropTypes.IBooleanValueGetter.md)

