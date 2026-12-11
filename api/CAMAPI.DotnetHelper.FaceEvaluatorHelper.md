# <a id="CAMAPI_DotnetHelper_FaceEvaluatorHelper"></a> Class FaceEvaluatorHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiFaceEvaluator](CAMAPI.SurfaceTypes.ICamApiFaceEvaluator.md)

```csharp
public static class FaceEvaluatorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FaceEvaluatorHelper](CAMAPI.DotnetHelper.FaceEvaluatorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_FaceEvaluatorHelper_FindNearestPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFaceEvaluator__STTypes_TST3DPoint_System_Double_"></a> FindNearestPoint\(ComWrapper<ICamApiFaceEvaluator\>, TST3DPoint, double\)

Find the point of the face nearest to the given point. When the projection onto the
surface falls outside the bounds of the face, the nearest point of its boundary is taken

```csharp
public static (bool Found, TST2DPoint UV) FindNearestPoint(this ComWrapper<ICamApiFaceEvaluator> evaluatorCom, TST3DPoint point, double tol)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceEvaluator](CAMAPI.SurfaceTypes.ICamApiFaceEvaluator.md)\>

`point` [TST3DPoint](STTypes.TST3DPoint.md)

`tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [Found](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,sttypes.tst2dpoint\-.found), [TST2DPoint](STTypes.TST2DPoint.md) [UV](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,sttypes.tst2dpoint\-.uv)\)

Whether a point was found, and its parameters on the surface of the face

### <a id="CAMAPI_DotnetHelper_FaceEvaluatorHelper_GetNormalAt_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFaceEvaluator__STTypes_TST2DPoint_"></a> GetNormalAt\(ComWrapper<ICamApiFaceEvaluator\>, TST2DPoint\)

Unit normal of the face at the parameters UV, taken with the orientation of the face

```csharp
public static TST3DPoint GetNormalAt(this ComWrapper<ICamApiFaceEvaluator> evaluatorCom, TST2DPoint uv)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceEvaluator](CAMAPI.SurfaceTypes.ICamApiFaceEvaluator.md)\>

`uv` [TST2DPoint](STTypes.TST2DPoint.md)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

