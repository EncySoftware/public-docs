# <a id="CAMAPI_GeomPicker_ICamApiGeomPicker"></a> Interface ICamApiGeomPicker

Namespace: [CAMAPI.GeomPicker](CAMAPI.GeomPicker.md)  
Assembly: CAMAPI.GeomPicker.dll  

```csharp
[Guid("00D1CC83-D839-4D5A-8C0D-B90138AFCF61")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiGeomPicker
```

## Properties

### <a id="CAMAPI_GeomPicker_ICamApiGeomPicker_AvailableEntityTypes"></a> AvailableEntityTypes

```csharp
ushort AvailableEntityTypes { get; set; }
```

#### Property Value

 [ushort](https://learn.microsoft.com/dotnet/api/system.uint16)

### <a id="CAMAPI_GeomPicker_ICamApiGeomPicker_ButtonCaption_System_Int32_"></a> ButtonCaption\[int\]

```csharp
string ButtonCaption[int index] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_GeomPicker_ICamApiGeomPicker_ButtonCount"></a> ButtonCount

```csharp
int ButtonCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_GeomPicker_ICamApiGeomPicker_ButtonEnabled_System_Int32_"></a> ButtonEnabled\[int\]

```csharp
bool ButtonEnabled[int index] { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_GeomPicker_ICamApiGeomPicker_ButtonHint_System_Int32_"></a> ButtonHint\[int\]

```csharp
string ButtonHint[int index] { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_GeomPicker_ICamApiGeomPicker_ButtonType_System_Int32_"></a> ButtonType\[int\]

```csharp
TCamApiGeomPickerButton ButtonType[int index] { get; }
```

#### Property Value

 [TCamApiGeomPickerButton](CAMAPI.GeomPicker.TCamApiGeomPickerButton.md)

### <a id="CAMAPI_GeomPicker_ICamApiGeomPicker_ButtonVisible_System_Int32_"></a> ButtonVisible\[int\]

```csharp
bool ButtonVisible[int index] { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_GeomPicker_ICamApiGeomPicker_OnClose"></a> OnClose

```csharp
ICamApiGeomPickerOnClose OnClose { get; set; }
```

#### Property Value

 [ICamApiGeomPickerOnClose](CAMAPI.GeomPicker.ICamApiGeomPickerOnClose.md)

### <a id="CAMAPI_GeomPicker_ICamApiGeomPicker_Title"></a> Title

```csharp
string Title { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_GeomPicker_ICamApiGeomPicker_Show"></a> Show\(\)

```csharp
void Show()
```

