# <a id="CAMAPI_ModelFormerTypes_ICamApiPolygonalPrismModelItem"></a> Interface ICamApiPolygonalPrismModelItem

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[Guid("2F6D0B95-83D9-42CA-AEFC-67F462B75844")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiPolygonalPrismModelItem
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiPolygonalPrismModelItem_Angle"></a> Angle

```csharp
double Angle { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiPolygonalPrismModelItem_Axis"></a> Axis

```csharp
TCylinderAxisType Axis { get; set; }
```

#### Property Value

 [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiPolygonalPrismModelItem_Center"></a> Center

```csharp
TST3DPoint Center { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiPolygonalPrismModelItem_HMax"></a> HMax

```csharp
double HMax { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiPolygonalPrismModelItem_HMin"></a> HMin

```csharp
double HMin { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiPolygonalPrismModelItem_InscribedR"></a> InscribedR

```csharp
double InscribedR { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiPolygonalPrismModelItem_SideFacetCount"></a> SideFacetCount

```csharp
int SideFacetCount { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiPolygonalPrismModelItem_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiPolygonalPrismModelItem_SetAngle_System_Double_"></a> SetAngle\(double\)

```csharp
void SetAngle(double Angle)
```

#### Parameters

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

