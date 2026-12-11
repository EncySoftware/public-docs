# <a id="CADIPC_DotnetHelper_CadApiSketchFaceHelper"></a> Class CadApiSketchFaceHelper

Namespace: [CADIPC.DotnetHelper](CADIPC.DotnetHelper.md)  
Assembly: CADIPC.DotnetHelper.dll  

Helper extensions for [ICadIpcSketchFace](CADIPC.Model.ICadIpcSketchFace.md).

```csharp
public static class CadApiSketchFaceHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CadApiSketchFaceHelper](CADIPC.DotnetHelper.CadApiSketchFaceHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CADIPC_DotnetHelper_CadApiSketchFaceHelper_Area_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketchFace__"></a> Area\(ComWrapper<ICadIpcSketchFace\>\)

Signed planar area of the face in the sketch coordinate system.

```csharp
public static double Area(this ComWrapper<ICadIpcSketchFace> faceCom)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketchFace](CADIPC.Model.ICadIpcSketchFace.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_DotnetHelper_CadApiSketchFaceHelper_BaseZ_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketchFace__"></a> BaseZ\(ComWrapper<ICadIpcSketchFace\>\)

Z coordinate of the face within the sketch's local coordinate system.

```csharp
public static double BaseZ(this ComWrapper<ICadIpcSketchFace> faceCom)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketchFace](CADIPC.Model.ICadIpcSketchFace.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_DotnetHelper_CadApiSketchFaceHelper_EnumerateSegments_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketchFace__"></a> EnumerateSegments\(ComWrapper<ICadIpcSketchFace\>\)

Enumerate segments. Dispose each returned wrapper and keep the geometry unchanged while enumerating.

```csharp
public static IEnumerable<ComWrapper<ICadIpcSegment>> EnumerateSegments(this ComWrapper<ICadIpcSketchFace> owner)
```

#### Parameters

`owner` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketchFace](CADIPC.Model.ICadIpcSketchFace.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSegment](CADIPC.Model.ICadIpcSegment.md)\>\>

### <a id="CADIPC_DotnetHelper_CadApiSketchFaceHelper_Segment_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketchFace__System_Int32_"></a> Segment\(ComWrapper<ICadIpcSketchFace\>, int\)

Return the segment at the given zero-based index.

```csharp
public static ComWrapper<ICadIpcSegment> Segment(this ComWrapper<ICadIpcSketchFace> owner, int index)
```

#### Parameters

`owner` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketchFace](CADIPC.Model.ICadIpcSketchFace.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSegment](CADIPC.Model.ICadIpcSegment.md)\>

### <a id="CADIPC_DotnetHelper_CadApiSketchFaceHelper_SegmentCount_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketchFace__"></a> SegmentCount\(ComWrapper<ICadIpcSketchFace\>\)

Number of segments exposed by CADAPI; construction points are excluded.

```csharp
public static int SegmentCount(this ComWrapper<ICadIpcSketchFace> owner)
```

#### Parameters

`owner` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketchFace](CADIPC.Model.ICadIpcSketchFace.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

