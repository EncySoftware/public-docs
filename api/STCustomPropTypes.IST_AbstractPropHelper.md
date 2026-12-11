# <a id="STCustomPropTypes_IST_AbstractPropHelper"></a> Interface IST\_AbstractPropHelper

Namespace: [STCustomPropTypes](STCustomPropTypes.md)  
Assembly: STCustomPropTypes.dll  

```csharp
[Guid("80EAAB57-53C4-436C-AA43-CC7B81CE5325")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IST_AbstractPropHelper : IST_CustomProp
```

#### Implements

[IST\_CustomProp](STCustomPropTypes.IST\_CustomProp.md)

## Properties

### <a id="STCustomPropTypes_IST_AbstractPropHelper_ButtonDisplayName_System_Int32_"></a> ButtonDisplayName\[int\]

```csharp
string ButtonDisplayName[int i] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_AbstractPropHelper_ButtonHelpText_System_Int32_"></a> ButtonHelpText\[int\]

```csharp
string ButtonHelpText[int i] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_AbstractPropHelper_ButtonIconPath_System_Int32_"></a> ButtonIconPath\[int\]

```csharp
string ButtonIconPath[int i] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_AbstractPropHelper_ButtonMode_System_Int32_"></a> ButtonMode\[int\]

```csharp
TCustomPropButtonState ButtonMode[int i] { get; set; }
```

#### Property Value

 [TCustomPropButtonState](STCustomPropTypes.TCustomPropButtonState.md)

### <a id="STCustomPropTypes_IST_AbstractPropHelper_ButtonQuantity"></a> ButtonQuantity

```csharp
int ButtonQuantity { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STCustomPropTypes_IST_AbstractPropHelper_Caption"></a> Caption

```csharp
string Caption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_AbstractPropHelper_ClickAction_System_Int32_"></a> ClickAction\[int\]

```csharp
IButtonClickAction ClickAction[int i] { get; set; }
```

#### Property Value

 [IButtonClickAction](STCustomPropTypes.IButtonClickAction.md)

### <a id="STCustomPropTypes_IST_AbstractPropHelper_EnabledGetter"></a> EnabledGetter

```csharp
IBooleanValueGetter EnabledGetter { get; set; }
```

#### Property Value

 [IBooleanValueGetter](STCustomPropTypes.IBooleanValueGetter.md)

### <a id="STCustomPropTypes_IST_AbstractPropHelper_HasHint"></a> HasHint

```csharp
bool HasHint { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STCustomPropTypes_IST_AbstractPropHelper_Hint"></a> Hint

```csharp
string Hint { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_AbstractPropHelper_IconFile"></a> IconFile

```csharp
string IconFile { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_AbstractPropHelper_IsStructural"></a> IsStructural

```csharp
IBooleanValueGetter IsStructural { get; set; }
```

#### Property Value

 [IBooleanValueGetter](STCustomPropTypes.IBooleanValueGetter.md)

### <a id="STCustomPropTypes_IST_AbstractPropHelper_PropID"></a> PropID

```csharp
string PropID { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_AbstractPropHelper_PropIsExpandedGetter"></a> PropIsExpandedGetter

```csharp
IBooleanValueGetter PropIsExpandedGetter { get; set; }
```

#### Property Value

 [IBooleanValueGetter](STCustomPropTypes.IBooleanValueGetter.md)

### <a id="STCustomPropTypes_IST_AbstractPropHelper_PropIsExpandedSetter"></a> PropIsExpandedSetter

```csharp
IBooleanValueSetter PropIsExpandedSetter { get; set; }
```

#### Property Value

 [IBooleanValueSetter](STCustomPropTypes.IBooleanValueSetter.md)

### <a id="STCustomPropTypes_IST_AbstractPropHelper_PropType"></a> PropType

```csharp
TCustomPropType PropType { get; }
```

#### Property Value

 [TCustomPropType](STCustomPropTypes.TCustomPropType.md)

### <a id="STCustomPropTypes_IST_AbstractPropHelper_RestoreValueProc"></a> RestoreValueProc

```csharp
IST_CustomPropDefaultable RestoreValueProc { get; set; }
```

#### Property Value

 [IST\_CustomPropDefaultable](STCustomPropTypes.IST\_CustomPropDefaultable.md)

### <a id="STCustomPropTypes_IST_AbstractPropHelper_UnitsStr"></a> UnitsStr

```csharp
string UnitsStr { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_AbstractPropHelper_Visible"></a> Visible

```csharp
IBooleanValueGetter Visible { get; set; }
```

#### Property Value

 [IBooleanValueGetter](STCustomPropTypes.IBooleanValueGetter.md)

