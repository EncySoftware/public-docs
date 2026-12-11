# <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithHoles"></a> Interface ICamIpcModelFormerWithHoles

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("C2E303E5-D44F-434B-BBD4-BEA00CE12C2E")]
public interface ICamIpcModelFormerWithHoles
```

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithHoles_AddHoleFromFeature_CAMIPC_FeatureFinder_ICamIpcFeature_"></a> AddHoleFromFeature\(ICamIpcFeature\)

```csharp
ICamIpcListModelItem AddHoleFromFeature(ICamIpcFeature Feature)
```

#### Parameters

`Feature` [ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)

#### Returns

 [ICamIpcListModelItem](CAMIPC.ModelFormerTypes.ICamIpcListModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithHoles_AddHolesSelected"></a> AddHolesSelected\(\)

```csharp
ICamIpcListModelItem AddHolesSelected()
```

#### Returns

 [ICamIpcListModelItem](CAMIPC.ModelFormerTypes.ICamIpcListModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithHoles_CreateNewHole_STTypes_TST3DMatrix_System_Double_"></a> CreateNewHole\(TST3DMatrix, double\)

```csharp
ICamIpcHoleModelItem CreateNewHole(TST3DMatrix HoleLCS, double Diameter)
```

#### Parameters

`HoleLCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

`Diameter` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ICamIpcHoleModelItem](CAMIPC.ModelFormerTypes.ICamIpcHoleModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithHoles_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

