# <a id="STCustomPropTypes_IST_CustomPropWithButtons"></a> Interface IST\_CustomPropWithButtons

Namespace: [STCustomPropTypes](STCustomPropTypes.md)  
Assembly: STCustomPropTypes.dll  

```csharp
[Guid("609D3621-E927-4EC9-83E0-CFFC0DED082D")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IST_CustomPropWithButtons
```

## Properties

### <a id="STCustomPropTypes_IST_CustomPropWithButtons_ButtonCaption_System_Int32_"></a> ButtonCaption\[int\]

```csharp
string ButtonCaption[int i] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomPropWithButtons_ButtonHint_System_Int32_"></a> ButtonHint\[int\]

```csharp
string ButtonHint[int i] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomPropWithButtons_ButtonIconFile_System_Int32_"></a> ButtonIconFile\[int\]

```csharp
string ButtonIconFile[int i] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomPropWithButtons_ButtonState_System_Int32_"></a> ButtonState\[int\]

```csharp
TCustomPropButtonState ButtonState[int i] { get; }
```

#### Property Value

 [TCustomPropButtonState](STCustomPropTypes.TCustomPropButtonState.md)

### <a id="STCustomPropTypes_IST_CustomPropWithButtons_ButtonsCount"></a> ButtonsCount

```csharp
int ButtonsCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="STCustomPropTypes_IST_CustomPropWithButtons_OnButtonClick_System_Int32_System_Object_"></a> OnButtonClick\(int, object\)

```csharp
void OnButtonClick(int BtnIndex, object Sender)
```

#### Parameters

`BtnIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Sender` [object](https://learn.microsoft.com/dotnet/api/system.object)

