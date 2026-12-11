# <a id="CAMAPI_DotnetHelper_CurveModelItemHelper"></a> Class CurveModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCurveModelItem](CAMAPI.ModelFormerTypes.ICamApiCurveModelItem.md)

```csharp
public static class CurveModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CurveModelItemHelper](CAMAPI.DotnetHelper.CurveModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CurveModelItemHelper_Curve_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurveModelItem__"></a> Curve\(ComWrapper<ICamApiCurveModelItem\>\)

```csharp
public static ComWrapper<ICamApiAbstractCurve> Curve(this ComWrapper<ICamApiCurveModelItem> curveModelItemCom)
```

#### Parameters

`curveModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurveModelItem](CAMAPI.ModelFormerTypes.ICamApiCurveModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAbstractCurve](CAMAPI.CurveTypes.ICamApiAbstractCurve.md)\>

### <a id="CAMAPI_DotnetHelper_CurveModelItemHelper_GetCurve_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurveModelItem__STTypes_TST3DMatrix_"></a> GetCurve\(ComWrapper<ICamApiCurveModelItem\>, TST3DMatrix\)

```csharp
public static ComWrapper<ICamApiAbstractCurve> GetCurve(this ComWrapper<ICamApiCurveModelItem> curveModelItemCom, TST3DMatrix lcs)
```

#### Parameters

`curveModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurveModelItem](CAMAPI.ModelFormerTypes.ICamApiCurveModelItem.md)\>

`lcs` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAbstractCurve](CAMAPI.CurveTypes.ICamApiAbstractCurve.md)\>

