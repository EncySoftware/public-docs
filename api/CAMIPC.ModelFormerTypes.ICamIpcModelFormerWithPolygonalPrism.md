# <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPolygonalPrism"></a> Interface ICamIpcModelFormerWithPolygonalPrism

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("7E40D935-2B16-4F8A-A0C3-4B9E1F73C6D8")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcModelFormerWithPolygonalPrism
```

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPolygonalPrism_AddPolygonalPrism_CAMAPI_ModelFormerTypes_TCylinderAxisType_STTypes_TST3DPoint_System_Double_System_Double_System_Double_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddPolygonalPrism\(TCylinderAxisType, TST3DPoint, double, double, double, int, ref TExecuteContext\)

```csharp
ICamIpcPolygonalPrismModelItem AddPolygonalPrism(TCylinderAxisType Axis, TST3DPoint Center, double HMin, double HMax, double InscribedR, int SideFacetCount, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`Center` [TST3DPoint](STTypes.TST3DPoint.md)

`HMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`HMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`InscribedR` [double](https://learn.microsoft.com/dotnet/api/system.double)

`SideFacetCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcPolygonalPrismModelItem](CAMIPC.ModelFormerTypes.ICamIpcPolygonalPrismModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPolygonalPrism_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

