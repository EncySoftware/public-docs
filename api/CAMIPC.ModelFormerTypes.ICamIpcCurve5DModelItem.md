# <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve5DModelItem"></a> Interface ICamIpcCurve5DModelItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("7A525978-8678-401D-8458-9F6355A0167D")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcCurve5DModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve5DModelItem_AlternateDirection"></a> AlternateDirection

```csharp
bool AlternateDirection { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve5DModelItem_AlternateFrontSide"></a> AlternateFrontSide

```csharp
bool AlternateFrontSide { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve5DModelItem_Curve"></a> Curve

```csharp
ICamIpcCurve5D Curve { get; }
```

#### Property Value

 [ICamIpcCurve5D](CAMIPC.CurveTypes.ICamIpcCurve5D.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve5DModelItem_EndNormal"></a> EndNormal

```csharp
TST3DPoint EndNormal { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve5DModelItem_EndPoint"></a> EndPoint

```csharp
TST3DPoint EndPoint { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve5DModelItem_EndTangent"></a> EndTangent

```csharp
TST3DPoint EndTangent { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve5DModelItem_FeedPoints"></a> FeedPoints

```csharp
ICamIpcFeedPointList FeedPoints { get; }
```

#### Property Value

 [ICamIpcFeedPointList](CAMIPC.ModelFormerTypes.ICamIpcFeedPointList.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve5DModelItem_Height"></a> Height

```csharp
double Height { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve5DModelItem_InterpolationMode"></a> InterpolationMode

```csharp
TModelFormerInterpolationMode InterpolationMode { get; set; }
```

#### Property Value

 [TModelFormerInterpolationMode](CAMAPI.ModelFormerTypes.TModelFormerInterpolationMode.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve5DModelItem_StartNormal"></a> StartNormal

```csharp
TST3DPoint StartNormal { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve5DModelItem_StartPoint"></a> StartPoint

```csharp
TST3DPoint StartPoint { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve5DModelItem_StartTangent"></a> StartTangent

```csharp
TST3DPoint StartTangent { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve5DModelItem_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve5DModelItem_UseCustomVectors"></a> UseCustomVectors

```csharp
bool UseCustomVectors { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCurve5DModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

