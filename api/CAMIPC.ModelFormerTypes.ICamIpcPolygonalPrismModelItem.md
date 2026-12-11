# <a id="CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem"></a> Interface ICamIpcPolygonalPrismModelItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("6D3FC820-14A7-4C9E-B1F6-3A8D0E62B5C7")]
public interface ICamIpcPolygonalPrismModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem_Angle"></a> Angle

```csharp
double Angle { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem_Axis"></a> Axis

```csharp
TCylinderAxisType Axis { get; set; }
```

#### Property Value

 [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem_Center"></a> Center

```csharp
TST3DPoint Center { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem_HMax"></a> HMax

```csharp
double HMax { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem_HMin"></a> HMin

```csharp
double HMin { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem_InscribedR"></a> InscribedR

```csharp
double InscribedR { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem_SideFacetCount"></a> SideFacetCount

```csharp
int SideFacetCount { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem_SetAngle_System_Double_"></a> SetAngle\(double\)

```csharp
void SetAngle(double Angle)
```

#### Parameters

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

