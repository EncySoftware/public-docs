# <a id="CAMAPI_UIDialogs_ICAMAPI_UIDialogWindow"></a> Interface ICAMAPI\_UIDialogWindow

Namespace: [CAMAPI.UIDialogs](CAMAPI.UIDialogs.md)  
Assembly: CAMAPI.UIDialogs.dll  

```csharp
[Guid("4366CC85-E793-4FF0-A2D4-A9C4C81FAEB1")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICAMAPI_UIDialogWindow
```

## Properties

### <a id="CAMAPI_UIDialogs_ICAMAPI_UIDialogWindow_Buttons"></a> Buttons

```csharp
ushort Buttons { get; set; }
```

#### Property Value

 [ushort](https://learn.microsoft.com/dotnet/api/system.uint16)

### <a id="CAMAPI_UIDialogs_ICAMAPI_UIDialogWindow_OnClose"></a> OnClose

```csharp
ICAMAPI_UIDialogWindowOnClose OnClose { get; set; }
```

#### Property Value

 [ICAMAPI\_UIDialogWindowOnClose](CAMAPI.UIDialogs.ICAMAPI\_UIDialogWindowOnClose.md)

### <a id="CAMAPI_UIDialogs_ICAMAPI_UIDialogWindow_PropIterator"></a> PropIterator

```csharp
IST_CustomPropIterator PropIterator { get; set; }
```

#### Property Value

 [IST\_CustomPropIterator](STCustomPropTypes.IST_CustomPropIterator.md)

### <a id="CAMAPI_UIDialogs_ICAMAPI_UIDialogWindow_PropIteratorGetter"></a> PropIteratorGetter

```csharp
IPropIteratorGetter PropIteratorGetter { get; set; }
```

#### Property Value

 [IPropIteratorGetter](CAMAPI.UIDialogs.IPropIteratorGetter.md)

### <a id="CAMAPI_UIDialogs_ICAMAPI_UIDialogWindow_WindowCaption"></a> WindowCaption

```csharp
string WindowCaption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_UIDialogs_ICAMAPI_UIDialogWindow_Refresh"></a> Refresh\(\)

```csharp
void Refresh()
```

### <a id="CAMAPI_UIDialogs_ICAMAPI_UIDialogWindow_Show"></a> Show\(\)

```csharp
void Show()
```

### <a id="CAMAPI_UIDialogs_ICAMAPI_UIDialogWindow_ShowModal"></a> ShowModal\(\)

```csharp
TUIButtonType ShowModal()
```

#### Returns

 [TUIButtonType](CAMAPI.UIDialogs.TUIButtonType.md)

