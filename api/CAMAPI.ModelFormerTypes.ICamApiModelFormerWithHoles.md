# <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithHoles"></a> Interface ICamApiModelFormerWithHoles

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("EBD95D9F-12D6-41C7-9EDC-E349588531AF")]
public interface ICamApiModelFormerWithHoles
```

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithHoles_AddHoleFromFeature_CAMAPI_FeatureFinder_ICamApiFeature_"></a> AddHoleFromFeature\(ICamApiFeature\)

```csharp
ICamApiListModelItem AddHoleFromFeature(ICamApiFeature Feature)
```

#### Parameters

`Feature` [ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)

#### Returns

 [ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithHoles_AddHolesBatch_CAMAPI_ModelFormerTypes_ICamApiHoleSpecList_"></a> AddHolesBatch\(ICamApiHoleSpecList\)

```csharp
ICamApiListModelItem AddHolesBatch(ICamApiHoleSpecList Specs)
```

#### Parameters

`Specs` [ICamApiHoleSpecList](CAMAPI.ModelFormerTypes.ICamApiHoleSpecList.md)

#### Returns

 [ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithHoles_AddHolesSelected"></a> AddHolesSelected\(\)

```csharp
ICamApiListModelItem AddHolesSelected()
```

#### Returns

 [ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithHoles_CreateHoleSpecList"></a> CreateHoleSpecList\(\)

```csharp
ICamApiHoleSpecList CreateHoleSpecList()
```

#### Returns

 [ICamApiHoleSpecList](CAMAPI.ModelFormerTypes.ICamApiHoleSpecList.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithHoles_CreateNewHole_STTypes_TST3DMatrix_System_Double_"></a> CreateNewHole\(TST3DMatrix, double\)

```csharp
ICamApiHoleModelItem CreateNewHole(TST3DMatrix HoleLCS, double Diameter)
```

#### Parameters

`HoleLCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

`Diameter` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ICamApiHoleModelItem](CAMAPI.ModelFormerTypes.ICamApiHoleModelItem.md)

