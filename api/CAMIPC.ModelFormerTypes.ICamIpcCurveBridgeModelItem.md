# <a id="CAMIPC_ModelFormerTypes_ICamIpcCurveBridgeModelItem"></a> Interface ICamIpcCurveBridgeModelItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("8F33F9A2-CDDF-4C96-923D-B07DB342F112")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcCurveBridgeModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurveBridgeModelItem_IsInvalid"></a> IsInvalid

```csharp
bool IsInvalid { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurveBridgeModelItem_Position"></a> Position

```csharp
double Position { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurveBridgeModelItem_GetHeight_CAMAPI_ModelFormerTypes_TBridgeHeightMode__System_Double__"></a> GetHeight\(out TBridgeHeightMode, out double\)

```csharp
void GetHeight(out TBridgeHeightMode Mode, out double Value)
```

#### Parameters

`Mode` [TBridgeHeightMode](CAMAPI.ModelFormerTypes.TBridgeHeightMode.md)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurveBridgeModelItem_GetHeightIsDefault"></a> GetHeightIsDefault\(\)

```csharp
bool GetHeightIsDefault()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurveBridgeModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurveBridgeModelItem_GetSize_CAMAPI_ModelFormerTypes_TBridgeDimMode__System_Double__"></a> GetSize\(out TBridgeDimMode, out double\)

```csharp
void GetSize(out TBridgeDimMode Mode, out double Value)
```

#### Parameters

`Mode` [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurveBridgeModelItem_GetSizeIsDefault"></a> GetSizeIsDefault\(\)

```csharp
bool GetSizeIsDefault()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurveBridgeModelItem_SetHeight_CAMAPI_ModelFormerTypes_TBridgeHeightMode_System_Double_"></a> SetHeight\(TBridgeHeightMode, double\)

```csharp
void SetHeight(TBridgeHeightMode Mode, double Value)
```

#### Parameters

`Mode` [TBridgeHeightMode](CAMAPI.ModelFormerTypes.TBridgeHeightMode.md)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurveBridgeModelItem_SetHeightIsDefault_System_Boolean_"></a> SetHeightIsDefault\(bool\)

```csharp
void SetHeightIsDefault(bool IsDefault)
```

#### Parameters

`IsDefault` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurveBridgeModelItem_SetSize_CAMAPI_ModelFormerTypes_TBridgeDimMode_System_Double_"></a> SetSize\(TBridgeDimMode, double\)

```csharp
void SetSize(TBridgeDimMode Mode, double Value)
```

#### Parameters

`Mode` [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurveBridgeModelItem_SetSizeIsDefault_System_Boolean_"></a> SetSizeIsDefault\(bool\)

```csharp
void SetSizeIsDefault(bool IsDefault)
```

#### Parameters

`IsDefault` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

