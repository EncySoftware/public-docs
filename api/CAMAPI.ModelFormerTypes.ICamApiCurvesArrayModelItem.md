# <a id="CAMAPI_ModelFormerTypes_ICamApiCurvesArrayModelItem"></a> Interface ICamApiCurvesArrayModelItem

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[Guid("E74ACFF4-573D-46A9-88A3-C12433572B6F")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiCurvesArrayModelItem
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurvesArrayModelItem_SupportedCurveTypes"></a> SupportedCurveTypes

```csharp
int SupportedCurveTypes { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurvesArrayModelItem_GetCurveList_STTypes_TST3DMatrix_"></a> GetCurveList\(TST3DMatrix\)

```csharp
ICamApiAbstractCurveList GetCurveList(TST3DMatrix LCS)
```

#### Parameters

`LCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [ICamApiAbstractCurveList](CAMAPI.CurveTypes.ICamApiAbstractCurveList.md)

