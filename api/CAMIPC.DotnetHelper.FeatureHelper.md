# <a id="CAMIPC_DotnetHelper_FeatureHelper"></a> Class FeatureHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md) and specialised sub-interfaces.

```csharp
public static class FeatureHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FeatureHelper](CAMIPC.DotnetHelper.FeatureHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_FeatureHelper_AsChamferFeature_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> AsChamferFeature\(ComWrapper<ICamIpcFeature\>\)

```csharp
public static ComWrapper<ICamIpcChamferFeature> AsChamferFeature(this ComWrapper<ICamIpcFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcChamferFeature](CAMIPC.FeatureFinder.ICamIpcChamferFeature.md)\>

### <a id="CAMIPC_DotnetHelper_FeatureHelper_AsComplexHoleFeature_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> AsComplexHoleFeature\(ComWrapper<ICamIpcFeature\>\)

```csharp
public static ComWrapper<ICamIpcComplexHoleFeature> AsComplexHoleFeature(this ComWrapper<ICamIpcFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcComplexHoleFeature](CAMIPC.FeatureFinder.ICamIpcComplexHoleFeature.md)\>

### <a id="CAMIPC_DotnetHelper_FeatureHelper_AsEdgeFeature_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> AsEdgeFeature\(ComWrapper<ICamIpcFeature\>\)

```csharp
public static ComWrapper<ICamIpcEdgeFeature> AsEdgeFeature(this ComWrapper<ICamIpcFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdgeFeature](CAMIPC.FeatureFinder.ICamIpcEdgeFeature.md)\>

### <a id="CAMIPC_DotnetHelper_FeatureHelper_AsFilletFeature_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> AsFilletFeature\(ComWrapper<ICamIpcFeature\>\)

```csharp
public static ComWrapper<ICamIpcFilletFeature> AsFilletFeature(this ComWrapper<ICamIpcFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFilletFeature](CAMIPC.FeatureFinder.ICamIpcFilletFeature.md)\>

### <a id="CAMIPC_DotnetHelper_FeatureHelper_AsHoleFeature_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> AsHoleFeature\(ComWrapper<ICamIpcFeature\>\)

```csharp
public static ComWrapper<ICamIpcHoleFeature> AsHoleFeature(this ComWrapper<ICamIpcFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleFeature](CAMIPC.FeatureFinder.ICamIpcHoleFeature.md)\>

### <a id="CAMIPC_DotnetHelper_FeatureHelper_AsPlaneFeature_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> AsPlaneFeature\(ComWrapper<ICamIpcFeature\>\)

```csharp
public static ComWrapper<ICamIpcPlaneFeature> AsPlaneFeature(this ComWrapper<ICamIpcFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPlaneFeature](CAMIPC.FeatureFinder.ICamIpcPlaneFeature.md)\>

### <a id="CAMIPC_DotnetHelper_FeatureHelper_AsPocketFeature_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> AsPocketFeature\(ComWrapper<ICamIpcFeature\>\)

```csharp
public static ComWrapper<ICamIpcPocketFeature> AsPocketFeature(this ComWrapper<ICamIpcFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPocketFeature](CAMIPC.FeatureFinder.ICamIpcPocketFeature.md)\>

### <a id="CAMIPC_DotnetHelper_FeatureHelper_AsTangentEdgeFeature_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> AsTangentEdgeFeature\(ComWrapper<ICamIpcFeature\>\)

```csharp
public static ComWrapper<ICamIpcTangentEdgeFeature> AsTangentEdgeFeature(this ComWrapper<ICamIpcFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTangentEdgeFeature](CAMIPC.FeatureFinder.ICamIpcTangentEdgeFeature.md)\>

### <a id="CAMIPC_DotnetHelper_FeatureHelper_BaseEntityCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> BaseEntityCount\(ComWrapper<ICamIpcFeature\>\)

Number of base geometry entities that make up this feature.

```csharp
public static int BaseEntityCount(this ComWrapper<ICamIpcFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_BaseEntityName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__System_Int32_"></a> BaseEntityName\(ComWrapper<ICamIpcFeature\>, int\)

Display name of a base geometry entity (0..BaseEntityCount-1).

```csharp
public static string BaseEntityName(this ComWrapper<ICamIpcFeature> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_BaseEntityNames_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> BaseEntityNames\(ComWrapper<ICamIpcFeature\>\)

All base entity names for this feature.

```csharp
public static IReadOnlyList<string> BaseEntityNames(this ComWrapper<ICamIpcFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMIPC_DotnetHelper_FeatureHelper_BottomRadius_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcPocketFeature__"></a> BottomRadius\(ComWrapper<ICamIpcPocketFeature\>\)

```csharp
public static double BottomRadius(this ComWrapper<ICamIpcPocketFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPocketFeature](CAMIPC.FeatureFinder.ICamIpcPocketFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_BtmRc_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleFeature__"></a> BtmRc\(ComWrapper<ICamIpcHoleFeature\>\)

```csharp
public static double BtmRc(this ComWrapper<ICamIpcHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleFeature](CAMIPC.FeatureFinder.ICamIpcHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> Caption\(ComWrapper<ICamIpcFeature\>\)

```csharp
public static string Caption(this ComWrapper<ICamIpcFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_ChamferAngle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleFeature__"></a> ChamferAngle\(ComWrapper<ICamIpcHoleFeature\>\)

```csharp
public static double ChamferAngle(this ComWrapper<ICamIpcHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleFeature](CAMIPC.FeatureFinder.ICamIpcHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_ChamferSize_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleFeature__"></a> ChamferSize\(ComWrapper<ICamIpcHoleFeature\>\)

```csharp
public static double ChamferSize(this ComWrapper<ICamIpcHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleFeature](CAMIPC.FeatureFinder.ICamIpcHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_ChildGrooveCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleGrooveFeature__"></a> ChildGrooveCount\(ComWrapper<ICamIpcHoleGrooveFeature\>\)

```csharp
public static int ChildGrooveCount(this ComWrapper<ICamIpcHoleGrooveFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleGrooveFeature](CAMIPC.FeatureFinder.ICamIpcHoleGrooveFeature.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_CircumAngle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleFeature__"></a> CircumAngle\(ComWrapper<ICamIpcHoleFeature\>\)

```csharp
public static double CircumAngle(this ComWrapper<ICamIpcHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleFeature](CAMIPC.FeatureFinder.ICamIpcHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_CircumAngle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcComplexHoleFeature__"></a> CircumAngle\(ComWrapper<ICamIpcComplexHoleFeature\>\)

```csharp
public static double CircumAngle(this ComWrapper<ICamIpcComplexHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcComplexHoleFeature](CAMIPC.FeatureFinder.ICamIpcComplexHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_Convexity_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcPocketFeature__"></a> Convexity\(ComWrapper<ICamIpcPocketFeature\>\)

```csharp
public static int Convexity(this ComWrapper<ICamIpcPocketFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPocketFeature](CAMIPC.FeatureFinder.ICamIpcPocketFeature.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_Diameter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleFeature__"></a> Diameter\(ComWrapper<ICamIpcHoleFeature\>\)

```csharp
public static double Diameter(this ComWrapper<ICamIpcHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleFeature](CAMIPC.FeatureFinder.ICamIpcHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_EdgeGeomType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcTangentEdgeFeature__"></a> EdgeGeomType\(ComWrapper<ICamIpcTangentEdgeFeature\>\)

```csharp
public static TCamApiEdgeGeomType EdgeGeomType(this ComWrapper<ICamIpcTangentEdgeFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTangentEdgeFeature](CAMIPC.FeatureFinder.ICamIpcTangentEdgeFeature.md)\>

#### Returns

 [TCamApiEdgeGeomType](CAMAPI.FeatureFinder.TCamApiEdgeGeomType.md)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_FeatureType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> FeatureType\(ComWrapper<ICamIpcFeature\>\)

```csharp
public static TCamApiFeatureType FeatureType(this ComWrapper<ICamIpcFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [TCamApiFeatureType](CAMAPI.FeatureFinder.TCamApiFeatureType.md)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_GetGroove_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcComplexHoleFeature__System_Int32_"></a> GetGroove\(ComWrapper<ICamIpcComplexHoleFeature\>, int\)

```csharp
public static ComWrapper<ICamIpcFeature> GetGroove(this ComWrapper<ICamIpcComplexHoleFeature> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcComplexHoleFeature](CAMIPC.FeatureFinder.ICamIpcComplexHoleFeature.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

### <a id="CAMIPC_DotnetHelper_FeatureHelper_GetSubFeature_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__System_Int32_"></a> GetSubFeature\(ComWrapper<ICamIpcFeature\>, int\)

```csharp
public static ComWrapper<ICamIpcFeature> GetSubFeature(this ComWrapper<ICamIpcFeature> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

### <a id="CAMIPC_DotnetHelper_FeatureHelper_GrooveCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcComplexHoleFeature__"></a> GrooveCount\(ComWrapper<ICamIpcComplexHoleFeature\>\)

```csharp
public static int GrooveCount(this ComWrapper<ICamIpcComplexHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcComplexHoleFeature](CAMIPC.FeatureFinder.ICamIpcComplexHoleFeature.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_Height_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleFeature__"></a> Height\(ComWrapper<ICamIpcHoleFeature\>\)

```csharp
public static double Height(this ComWrapper<ICamIpcHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleFeature](CAMIPC.FeatureFinder.ICamIpcHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_Height_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcPocketFeature__"></a> Height\(ComWrapper<ICamIpcPocketFeature\>\)

```csharp
public static double Height(this ComWrapper<ICamIpcPocketFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPocketFeature](CAMIPC.FeatureFinder.ICamIpcPocketFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_Highlighted_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> Highlighted\(ComWrapper<ICamIpcFeature\>\)

True if the feature's base entities are transiently highlighted in the viewport.

```csharp
public static bool Highlighted(this ComWrapper<ICamIpcFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> Id\(ComWrapper<ICamIpcFeature\>\)

```csharp
public static string Id(this ComWrapper<ICamIpcFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_Index_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleGrooveFeature__"></a> Index\(ComWrapper<ICamIpcHoleGrooveFeature\>\)

```csharp
public static int Index(this ComWrapper<ICamIpcHoleGrooveFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleGrooveFeature](CAMIPC.FeatureFinder.ICamIpcHoleGrooveFeature.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_IsBlind_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleFeature__"></a> IsBlind\(ComWrapper<ICamIpcHoleFeature\>\)

```csharp
public static bool IsBlind(this ComWrapper<ICamIpcHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleFeature](CAMIPC.FeatureFinder.ICamIpcHoleFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_IsClosed_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcPocketFeature__"></a> IsClosed\(ComWrapper<ICamIpcPocketFeature\>\)

```csharp
public static bool IsClosed(this ComWrapper<ICamIpcPocketFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPocketFeature](CAMIPC.FeatureFinder.ICamIpcPocketFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_IsConicalHole_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcComplexHoleFeature__"></a> IsConicalHole\(ComWrapper<ICamIpcComplexHoleFeature\>\)

```csharp
public static bool IsConicalHole(this ComWrapper<ICamIpcComplexHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcComplexHoleFeature](CAMIPC.FeatureFinder.ICamIpcComplexHoleFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_IsConvex_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcTangentEdgeFeature__"></a> IsConvex\(ComWrapper<ICamIpcTangentEdgeFeature\>\)

```csharp
public static bool IsConvex(this ComWrapper<ICamIpcTangentEdgeFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTangentEdgeFeature](CAMIPC.FeatureFinder.ICamIpcTangentEdgeFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_IsCrossHole_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleFeature__"></a> IsCrossHole\(ComWrapper<ICamIpcHoleFeature\>\)

```csharp
public static bool IsCrossHole(this ComWrapper<ICamIpcHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleFeature](CAMIPC.FeatureFinder.ICamIpcHoleFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_IsMachined_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> IsMachined\(ComWrapper<ICamIpcFeature\>\)

```csharp
public static bool IsMachined(this ComWrapper<ICamIpcFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_IsSmooth_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcTangentEdgeFeature__"></a> IsSmooth\(ComWrapper<ICamIpcTangentEdgeFeature\>\)

```csharp
public static bool IsSmooth(this ComWrapper<ICamIpcTangentEdgeFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTangentEdgeFeature](CAMIPC.FeatureFinder.ICamIpcTangentEdgeFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_IsThroughFeature_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcPocketFeature__"></a> IsThroughFeature\(ComWrapper<ICamIpcPocketFeature\>\)

```csharp
public static bool IsThroughFeature(this ComWrapper<ICamIpcPocketFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPocketFeature](CAMIPC.FeatureFinder.ICamIpcPocketFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_IsValid_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> IsValid\(ComWrapper<ICamIpcFeature\>\)

```csharp
public static bool IsValid(this ComWrapper<ICamIpcFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_Lcs_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> Lcs\(ComWrapper<ICamIpcFeature\>\)

```csharp
public static TST3DMatrix Lcs(this ComWrapper<ICamIpcFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_MinCornerRadius_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcPocketFeature__"></a> MinCornerRadius\(ComWrapper<ICamIpcPocketFeature\>\)

```csharp
public static double MinCornerRadius(this ComWrapper<ICamIpcPocketFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPocketFeature](CAMIPC.FeatureFinder.ICamIpcPocketFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_PocketType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcPocketFeature__"></a> PocketType\(ComWrapper<ICamIpcPocketFeature\>\)

```csharp
public static TCamApiPocketType PocketType(this ComWrapper<ICamIpcPocketFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPocketFeature](CAMIPC.FeatureFinder.ICamIpcPocketFeature.md)\>

#### Returns

 [TCamApiPocketType](CAMAPI.FeatureFinder.TCamApiPocketType.md)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_Selected_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> Selected\(ComWrapper<ICamIpcFeature\>\)

```csharp
public static bool Selected(this ComWrapper<ICamIpcFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_SetHighlighted_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__System_Boolean_"></a> SetHighlighted\(ComWrapper<ICamIpcFeature\>, bool\)

Transiently highlight or unhighlight the feature's base entities in the viewport.
Unlike [SetSelected(ComWrapper\<ICamIpcFeature\>, bool)](CAMIPC.DotnetHelper.FeatureHelper.md#CAMIPC_DotnetHelper_FeatureHelper_SetSelected_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__System_Boolean_) it does not change the actual selection, so it is
suitable for hover-preview and is not captured as a macro selection step.

```csharp
public static void SetHighlighted(this ComWrapper<ICamIpcFeature> c, bool value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_SetSelected_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__System_Boolean_"></a> SetSelected\(ComWrapper<ICamIpcFeature\>, bool\)

Select or deselect the feature. Highlights the feature and its base entities
in the CAM viewport.

```csharp
public static void SetSelected(this ComWrapper<ICamIpcFeature> c, bool value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_ShapeBtmRc_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleGrooveFeature__"></a> ShapeBtmRc\(ComWrapper<ICamIpcHoleGrooveFeature\>\)

```csharp
public static double ShapeBtmRc(this ComWrapper<ICamIpcHoleGrooveFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleGrooveFeature](CAMIPC.FeatureFinder.ICamIpcHoleGrooveFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_ShapeDepth_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleGrooveFeature__"></a> ShapeDepth\(ComWrapper<ICamIpcHoleGrooveFeature\>\)

```csharp
public static double ShapeDepth(this ComWrapper<ICamIpcHoleGrooveFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleGrooveFeature](CAMIPC.FeatureFinder.ICamIpcHoleGrooveFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_ShapeDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleGrooveFeature__"></a> ShapeDiameter\(ComWrapper<ICamIpcHoleGrooveFeature\>\)

```csharp
public static double ShapeDiameter(this ComWrapper<ICamIpcHoleGrooveFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleGrooveFeature](CAMIPC.FeatureFinder.ICamIpcHoleGrooveFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_ShapeHeight_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleGrooveFeature__"></a> ShapeHeight\(ComWrapper<ICamIpcHoleGrooveFeature\>\)

```csharp
public static double ShapeHeight(this ComWrapper<ICamIpcHoleGrooveFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleGrooveFeature](CAMIPC.FeatureFinder.ICamIpcHoleGrooveFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_ShapeIsBlind_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleGrooveFeature__"></a> ShapeIsBlind\(ComWrapper<ICamIpcHoleGrooveFeature\>\)

```csharp
public static bool ShapeIsBlind(this ComWrapper<ICamIpcHoleGrooveFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleGrooveFeature](CAMIPC.FeatureFinder.ICamIpcHoleGrooveFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_ShapeRadius_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleGrooveFeature__"></a> ShapeRadius\(ComWrapper<ICamIpcHoleGrooveFeature\>\)

```csharp
public static double ShapeRadius(this ComWrapper<ICamIpcHoleGrooveFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleGrooveFeature](CAMIPC.FeatureFinder.ICamIpcHoleGrooveFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_ShapeTopRc_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleGrooveFeature__"></a> ShapeTopRc\(ComWrapper<ICamIpcHoleGrooveFeature\>\)

```csharp
public static double ShapeTopRc(this ComWrapper<ICamIpcHoleGrooveFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleGrooveFeature](CAMIPC.FeatureFinder.ICamIpcHoleGrooveFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_ShapeType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleGrooveFeature__"></a> ShapeType\(ComWrapper<ICamIpcHoleGrooveFeature\>\)

```csharp
public static TCamApiHoleGrooveShapeType ShapeType(this ComWrapper<ICamIpcHoleGrooveFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleGrooveFeature](CAMIPC.FeatureFinder.ICamIpcHoleGrooveFeature.md)\>

#### Returns

 [TCamApiHoleGrooveShapeType](CAMAPI.FeatureFinder.TCamApiHoleGrooveShapeType.md)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_SideLength_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcPocketFeature__"></a> SideLength\(ComWrapper<ICamIpcPocketFeature\>\)

```csharp
public static double SideLength(this ComWrapper<ICamIpcPocketFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPocketFeature](CAMIPC.FeatureFinder.ICamIpcPocketFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_Size_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFilletFeature__"></a> Size\(ComWrapper<ICamIpcFilletFeature\>\)

```csharp
public static double Size(this ComWrapper<ICamIpcFilletFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFilletFeature](CAMIPC.FeatureFinder.ICamIpcFilletFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_Size_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcChamferFeature__"></a> Size\(ComWrapper<ICamIpcChamferFeature\>\)

```csharp
public static double Size(this ComWrapper<ICamIpcChamferFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcChamferFeature](CAMIPC.FeatureFinder.ICamIpcChamferFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_Size_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcPlaneFeature__"></a> Size\(ComWrapper<ICamIpcPlaneFeature\>\)

```csharp
public static double Size(this ComWrapper<ICamIpcPlaneFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPlaneFeature](CAMIPC.FeatureFinder.ICamIpcPlaneFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_Size_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcEdgeFeature__"></a> Size\(ComWrapper<ICamIpcEdgeFeature\>\)

```csharp
public static double Size(this ComWrapper<ICamIpcEdgeFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdgeFeature](CAMIPC.FeatureFinder.ICamIpcEdgeFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_Size_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcTangentEdgeFeature__"></a> Size\(ComWrapper<ICamIpcTangentEdgeFeature\>\)

```csharp
public static double Size(this ComWrapper<ICamIpcTangentEdgeFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTangentEdgeFeature](CAMIPC.FeatureFinder.ICamIpcTangentEdgeFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_Status_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> Status\(ComWrapper<ICamIpcFeature\>\)

```csharp
public static TCamApiFeatureStatus Status(this ComWrapper<ICamIpcFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [TCamApiFeatureStatus](CAMAPI.FeatureFinder.TCamApiFeatureStatus.md)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_SubFeatureCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> SubFeatureCount\(ComWrapper<ICamIpcFeature\>\)

```csharp
public static int SubFeatureCount(this ComWrapper<ICamIpcFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_TaperAngle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleFeature__"></a> TaperAngle\(ComWrapper<ICamIpcHoleFeature\>\)

```csharp
public static double TaperAngle(this ComWrapper<ICamIpcHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleFeature](CAMIPC.FeatureFinder.ICamIpcHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_ThreadHeight_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleFeature__"></a> ThreadHeight\(ComWrapper<ICamIpcHoleFeature\>\)

```csharp
public static double ThreadHeight(this ComWrapper<ICamIpcHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleFeature](CAMIPC.FeatureFinder.ICamIpcHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_ThreadOD_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleFeature__"></a> ThreadOD\(ComWrapper<ICamIpcHoleFeature\>\)

```csharp
public static double ThreadOD(this ComWrapper<ICamIpcHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleFeature](CAMIPC.FeatureFinder.ICamIpcHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_ThreadZMax_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleFeature__"></a> ThreadZMax\(ComWrapper<ICamIpcHoleFeature\>\)

```csharp
public static double ThreadZMax(this ComWrapper<ICamIpcHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleFeature](CAMIPC.FeatureFinder.ICamIpcHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_ThreadZMin_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleFeature__"></a> ThreadZMin\(ComWrapper<ICamIpcHoleFeature\>\)

```csharp
public static double ThreadZMin(this ComWrapper<ICamIpcHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleFeature](CAMIPC.FeatureFinder.ICamIpcHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_TipAngle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleFeature__"></a> TipAngle\(ComWrapper<ICamIpcHoleFeature\>\)

```csharp
public static double TipAngle(this ComWrapper<ICamIpcHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleFeature](CAMIPC.FeatureFinder.ICamIpcHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_TopRc_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcHoleFeature__"></a> TopRc\(ComWrapper<ICamIpcHoleFeature\>\)

```csharp
public static double TopRc(this ComWrapper<ICamIpcHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleFeature](CAMIPC.FeatureFinder.ICamIpcHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_ZMax_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> ZMax\(ComWrapper<ICamIpcFeature\>\)

```csharp
public static double ZMax(this ComWrapper<ICamIpcFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureHelper_ZMin_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> ZMin\(ComWrapper<ICamIpcFeature\>\)

```csharp
public static double ZMin(this ComWrapper<ICamIpcFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

