# <a id="CAMAPI_ModelFormerTypes_ICamApiCurveBridgeModelItem"></a> Interface ICamApiCurveBridgeModelItem

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("CCF34C4F-6823-48F9-80DC-6B722B31C0D9")]
public interface ICamApiCurveBridgeModelItem
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurveBridgeModelItem_IsInvalid"></a> IsInvalid

```csharp
bool IsInvalid { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurveBridgeModelItem_Position"></a> Position

```csharp
double Position { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurveBridgeModelItem_GetHeight_CAMAPI_ModelFormerTypes_TBridgeHeightMode__System_Double__"></a> GetHeight\(out TBridgeHeightMode, out double\)

```csharp
void GetHeight(out TBridgeHeightMode Mode, out double Value)
```

#### Parameters

`Mode` [TBridgeHeightMode](CAMAPI.ModelFormerTypes.TBridgeHeightMode.md)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurveBridgeModelItem_GetHeightIsDefault"></a> GetHeightIsDefault\(\)

```csharp
bool GetHeightIsDefault()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurveBridgeModelItem_GetSize_CAMAPI_ModelFormerTypes_TBridgeDimMode__System_Double__"></a> GetSize\(out TBridgeDimMode, out double\)

```csharp
void GetSize(out TBridgeDimMode Mode, out double Value)
```

#### Parameters

`Mode` [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurveBridgeModelItem_GetSizeIsDefault"></a> GetSizeIsDefault\(\)

```csharp
bool GetSizeIsDefault()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurveBridgeModelItem_SetHeight_CAMAPI_ModelFormerTypes_TBridgeHeightMode_System_Double_"></a> SetHeight\(TBridgeHeightMode, double\)

```csharp
void SetHeight(TBridgeHeightMode Mode, double Value)
```

#### Parameters

`Mode` [TBridgeHeightMode](CAMAPI.ModelFormerTypes.TBridgeHeightMode.md)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurveBridgeModelItem_SetHeightIsDefault_System_Boolean_"></a> SetHeightIsDefault\(bool\)

```csharp
void SetHeightIsDefault(bool IsDefault)
```

#### Parameters

`IsDefault` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurveBridgeModelItem_SetSize_CAMAPI_ModelFormerTypes_TBridgeDimMode_System_Double_"></a> SetSize\(TBridgeDimMode, double\)

```csharp
void SetSize(TBridgeDimMode Mode, double Value)
```

#### Parameters

`Mode` [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurveBridgeModelItem_SetSizeIsDefault_System_Boolean_"></a> SetSizeIsDefault\(bool\)

```csharp
void SetSizeIsDefault(bool IsDefault)
```

#### Parameters

`IsDefault` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

