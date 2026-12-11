# <a id="CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem"></a> Interface ICamApiCurve5DModelItem

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[Guid("8F4E2B1A-2D3E-4F0C-9C7B-3E5F0C6E4A1B")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiCurve5DModelItem
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem_AlternateDirection"></a> AlternateDirection

```csharp
bool AlternateDirection { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem_AlternateFrontSide"></a> AlternateFrontSide

```csharp
bool AlternateFrontSide { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem_Curve"></a> Curve

```csharp
ICamApiCurve5D Curve { get; }
```

#### Property Value

 [ICamApiCurve5D](CAMAPI.CurveTypes.ICamApiCurve5D.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem_EndNormal"></a> EndNormal

```csharp
TST3DPoint EndNormal { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem_EndPoint"></a> EndPoint

```csharp
TST3DPoint EndPoint { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem_EndTangent"></a> EndTangent

```csharp
TST3DPoint EndTangent { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem_FeedPoints"></a> FeedPoints

```csharp
ICamApiFeedPointList FeedPoints { get; }
```

#### Property Value

 [ICamApiFeedPointList](CAMAPI.ModelFormerTypes.ICamApiFeedPointList.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem_Height"></a> Height

```csharp
double Height { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem_InterpolationMode"></a> InterpolationMode

```csharp
TModelFormerInterpolationMode InterpolationMode { get; set; }
```

#### Property Value

 [TModelFormerInterpolationMode](CAMAPI.ModelFormerTypes.TModelFormerInterpolationMode.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem_StartNormal"></a> StartNormal

```csharp
TST3DPoint StartNormal { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem_StartPoint"></a> StartPoint

```csharp
TST3DPoint StartPoint { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem_StartTangent"></a> StartTangent

```csharp
TST3DPoint StartTangent { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem_UseCustomVectors"></a> UseCustomVectors

```csharp
bool UseCustomVectors { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

