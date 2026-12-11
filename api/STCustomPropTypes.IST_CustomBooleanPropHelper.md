# <a id="STCustomPropTypes_IST_CustomBooleanPropHelper"></a> Interface IST\_CustomBooleanPropHelper

Namespace: [STCustomPropTypes](STCustomPropTypes.md)  
Assembly: STCustomPropTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("BDA268BE-959D-460E-AE56-17953B9EBD53")]
public interface IST_CustomBooleanPropHelper : IST_AbstractPropHelper, IST_CustomProp
```

#### Implements

[IST\_AbstractPropHelper](STCustomPropTypes.IST\_AbstractPropHelper.md), 
[IST\_CustomProp](STCustomPropTypes.IST\_CustomProp.md)

## Properties

### <a id="STCustomPropTypes_IST_CustomBooleanPropHelper_ButtonDisplayName_System_Int32_"></a> ButtonDisplayName\[int\]

```csharp
string ButtonDisplayName[int i] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomBooleanPropHelper_ButtonHelpText_System_Int32_"></a> ButtonHelpText\[int\]

```csharp
string ButtonHelpText[int i] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomBooleanPropHelper_ButtonIconPath_System_Int32_"></a> ButtonIconPath\[int\]

```csharp
string ButtonIconPath[int i] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomBooleanPropHelper_ButtonMode_System_Int32_"></a> ButtonMode\[int\]

```csharp
TCustomPropButtonState ButtonMode[int i] { get; set; }
```

#### Property Value

 [TCustomPropButtonState](STCustomPropTypes.TCustomPropButtonState.md)

### <a id="STCustomPropTypes_IST_CustomBooleanPropHelper_ButtonQuantity"></a> ButtonQuantity

```csharp
int ButtonQuantity { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STCustomPropTypes_IST_CustomBooleanPropHelper_Caption"></a> Caption

```csharp
string Caption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomBooleanPropHelper_ClickAction_System_Int32_"></a> ClickAction\[int\]

```csharp
IButtonClickAction ClickAction[int i] { get; set; }
```

#### Property Value

 [IButtonClickAction](STCustomPropTypes.IButtonClickAction.md)

### <a id="STCustomPropTypes_IST_CustomBooleanPropHelper_EnabledGetter"></a> EnabledGetter

```csharp
IBooleanValueGetter EnabledGetter { get; set; }
```

#### Property Value

 [IBooleanValueGetter](STCustomPropTypes.IBooleanValueGetter.md)

### <a id="STCustomPropTypes_IST_CustomBooleanPropHelper_HasHint"></a> HasHint

```csharp
bool HasHint { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STCustomPropTypes_IST_CustomBooleanPropHelper_Hint"></a> Hint

```csharp
string Hint { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomBooleanPropHelper_IconFile"></a> IconFile

```csharp
string IconFile { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomBooleanPropHelper_IsStructural"></a> IsStructural

```csharp
IBooleanValueGetter IsStructural { get; set; }
```

#### Property Value

 [IBooleanValueGetter](STCustomPropTypes.IBooleanValueGetter.md)

### <a id="STCustomPropTypes_IST_CustomBooleanPropHelper_PropID"></a> PropID

```csharp
string PropID { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomBooleanPropHelper_PropIsExpandedGetter"></a> PropIsExpandedGetter

```csharp
IBooleanValueGetter PropIsExpandedGetter { get; set; }
```

#### Property Value

 [IBooleanValueGetter](STCustomPropTypes.IBooleanValueGetter.md)

### <a id="STCustomPropTypes_IST_CustomBooleanPropHelper_PropIsExpandedSetter"></a> PropIsExpandedSetter

```csharp
IBooleanValueSetter PropIsExpandedSetter { get; set; }
```

#### Property Value

 [IBooleanValueSetter](STCustomPropTypes.IBooleanValueSetter.md)

### <a id="STCustomPropTypes_IST_CustomBooleanPropHelper_PropType"></a> PropType

```csharp
TCustomPropType PropType { get; }
```

#### Property Value

 [TCustomPropType](STCustomPropTypes.TCustomPropType.md)

### <a id="STCustomPropTypes_IST_CustomBooleanPropHelper_RestoreValueProc"></a> RestoreValueProc

```csharp
IST_CustomPropDefaultable RestoreValueProc { get; set; }
```

#### Property Value

 [IST\_CustomPropDefaultable](STCustomPropTypes.IST\_CustomPropDefaultable.md)

### <a id="STCustomPropTypes_IST_CustomBooleanPropHelper_UnitsStr"></a> UnitsStr

```csharp
string UnitsStr { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomBooleanPropHelper_ValueGetter"></a> ValueGetter

```csharp
IBooleanValueGetter ValueGetter { get; set; }
```

#### Property Value

 [IBooleanValueGetter](STCustomPropTypes.IBooleanValueGetter.md)

### <a id="STCustomPropTypes_IST_CustomBooleanPropHelper_ValueSetter"></a> ValueSetter

```csharp
IBooleanValueSetter ValueSetter { get; set; }
```

#### Property Value

 [IBooleanValueSetter](STCustomPropTypes.IBooleanValueSetter.md)

### <a id="STCustomPropTypes_IST_CustomBooleanPropHelper_Visible"></a> Visible

```csharp
IBooleanValueGetter Visible { get; set; }
```

#### Property Value

 [IBooleanValueGetter](STCustomPropTypes.IBooleanValueGetter.md)

