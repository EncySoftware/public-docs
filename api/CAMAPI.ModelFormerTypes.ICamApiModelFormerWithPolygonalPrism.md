# <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPolygonalPrism"></a> Interface ICamApiModelFormerWithPolygonalPrism

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("12B7A505-7E24-4D1B-A469-8E141357EEF4")]
public interface ICamApiModelFormerWithPolygonalPrism
```

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPolygonalPrism_AddPolygonalPrism_CAMAPI_ModelFormerTypes_TCylinderAxisType_STTypes_TST3DPoint_System_Double_System_Double_System_Double_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> AddPolygonalPrism\(TCylinderAxisType, TST3DPoint, double, double, double, int, out TResultStatus\)

```csharp
ICamApiPolygonalPrismModelItem AddPolygonalPrism(TCylinderAxisType Axis, TST3DPoint Center, double HMin, double HMax, double InscribedR, int SideFacetCount, out TResultStatus ret)
```

#### Parameters

`Axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`Center` [TST3DPoint](STTypes.TST3DPoint.md)

`HMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`HMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`InscribedR` [double](https://learn.microsoft.com/dotnet/api/system.double)

`SideFacetCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiPolygonalPrismModelItem](CAMAPI.ModelFormerTypes.ICamApiPolygonalPrismModelItem.md)

