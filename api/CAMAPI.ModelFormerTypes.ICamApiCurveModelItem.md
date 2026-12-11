# <a id="CAMAPI_ModelFormerTypes_ICamApiCurveModelItem"></a> Interface ICamApiCurveModelItem

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("60B89642-486D-419C-8F53-70D9A4442855")]
public interface ICamApiCurveModelItem
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurveModelItem_Curve"></a> Curve

```csharp
ICamApiAbstractCurve Curve { get; }
```

#### Property Value

 [ICamApiAbstractCurve](CAMAPI.CurveTypes.ICamApiAbstractCurve.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurveModelItem_SupportedCurveTypes"></a> SupportedCurveTypes

```csharp
int SupportedCurveTypes { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiCurveModelItem_GetCurve_STTypes_TST3DMatrix_"></a> GetCurve\(TST3DMatrix\)

```csharp
ICamApiAbstractCurve GetCurve(TST3DMatrix LCS)
```

#### Parameters

`LCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [ICamApiAbstractCurve](CAMAPI.CurveTypes.ICamApiAbstractCurve.md)

