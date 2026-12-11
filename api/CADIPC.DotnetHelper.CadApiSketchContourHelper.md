# <a id="CADIPC_DotnetHelper_CadApiSketchContourHelper"></a> Class CadApiSketchContourHelper

Namespace: [CADIPC.DotnetHelper](CADIPC.DotnetHelper.md)  
Assembly: CADIPC.DotnetHelper.dll  

Helper extensions for [ICadIpcSketchContour](CADIPC.Model.ICadIpcSketchContour.md).

```csharp
public static class CadApiSketchContourHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CadApiSketchContourHelper](CADIPC.DotnetHelper.CadApiSketchContourHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CADIPC_DotnetHelper_CadApiSketchContourHelper_EnumerateSegments_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketchContour__"></a> EnumerateSegments\(ComWrapper<ICadIpcSketchContour\>\)

Enumerate segments. Dispose each returned wrapper and keep the geometry unchanged while enumerating.

```csharp
public static IEnumerable<ComWrapper<ICadIpcSegment>> EnumerateSegments(this ComWrapper<ICadIpcSketchContour> owner)
```

#### Parameters

`owner` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketchContour](CADIPC.Model.ICadIpcSketchContour.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSegment](CADIPC.Model.ICadIpcSegment.md)\>\>

### <a id="CADIPC_DotnetHelper_CadApiSketchContourHelper_Segment_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketchContour__System_Int32_"></a> Segment\(ComWrapper<ICadIpcSketchContour\>, int\)

Return the segment at the given zero-based index.

```csharp
public static ComWrapper<ICadIpcSegment> Segment(this ComWrapper<ICadIpcSketchContour> owner, int index)
```

#### Parameters

`owner` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketchContour](CADIPC.Model.ICadIpcSketchContour.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSegment](CADIPC.Model.ICadIpcSegment.md)\>

### <a id="CADIPC_DotnetHelper_CadApiSketchContourHelper_SegmentCount_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketchContour__"></a> SegmentCount\(ComWrapper<ICadIpcSketchContour\>\)

Number of segments making up this contour.

```csharp
public static int SegmentCount(this ComWrapper<ICadIpcSketchContour> contourCom)
```

#### Parameters

`contourCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketchContour](CADIPC.Model.ICadIpcSketchContour.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

