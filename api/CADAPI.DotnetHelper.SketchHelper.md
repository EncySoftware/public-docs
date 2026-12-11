# <a id="CADAPI_DotnetHelper_SketchHelper"></a> Class SketchHelper

Namespace: [CADAPI.DotnetHelper](CADAPI.DotnetHelper.md)  
Assembly: CADAPI.DotnetHelper.dll  

Helper extensions for [ICadApiSketch](CADAPI.Model.ICadApiSketch.md).

```csharp
public static class SketchHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SketchHelper](CADAPI.DotnetHelper.SketchHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CADAPI_DotnetHelper_SketchHelper_AddArc_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_String_"></a> AddArc\(ComWrapper<ICadApiSketch\>, double, double, double, double, double, double, double, string\)

```csharp
public static ComWrapper<ICadApiArc> AddArc(this ComWrapper<ICadApiSketch> sketchCom, double x1, double y1, double x2, double y2, double cx, double cy, double r, string id = "")
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`cx` [double](https://learn.microsoft.com/dotnet/api/system.double)

`cy` [double](https://learn.microsoft.com/dotnet/api/system.double)

`r` [double](https://learn.microsoft.com/dotnet/api/system.double)

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiArc](CADAPI.Model.ICadApiArc.md)\>

### <a id="CADAPI_DotnetHelper_SketchHelper_AddArc_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Boolean_System_String_"></a> AddArc\(ComWrapper<ICadApiSketch\>, double, double, double, double, double, double, double, bool, string\)

Arc from (x1, y1) to (x2, y2) around (cx, cy), constructed in the
specified direction: <code>false</code> is counter-clockwise and <code>true</code>
is clockwise. Radius is treated as an absolute value.

```csharp
public static ComWrapper<ICadApiArc> AddArc(this ComWrapper<ICadApiSketch> sketchCom, double x1, double y1, double x2, double y2, double cx, double cy, double r, bool clockwise, string id = "")
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`cx` [double](https://learn.microsoft.com/dotnet/api/system.double)

`cy` [double](https://learn.microsoft.com/dotnet/api/system.double)

`r` [double](https://learn.microsoft.com/dotnet/api/system.double)

`clockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiArc](CADAPI.Model.ICadApiArc.md)\>

### <a id="CADAPI_DotnetHelper_SketchHelper_AddArcFromCenter_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__System_Double_System_Double_System_Double_System_Double_System_Double_System_String_"></a> AddArcFromCenter\(ComWrapper<ICadApiSketch\>, double, double, double, double, double, string\)

Arc from centre (cx, cy) with radius r, from startAngle to endAngle
(degrees, CCW).

```csharp
public static ComWrapper<ICadApiArc> AddArcFromCenter(this ComWrapper<ICadApiSketch> sketchCom, double cx, double cy, double r, double startAngle, double endAngle, string id = "")
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

`cx` [double](https://learn.microsoft.com/dotnet/api/system.double)

`cy` [double](https://learn.microsoft.com/dotnet/api/system.double)

`r` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`endAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiArc](CADAPI.Model.ICadApiArc.md)\>

### <a id="CADAPI_DotnetHelper_SketchHelper_AddArcFromCenter_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__System_Double_System_Double_System_Double_System_Double_System_Double_System_Boolean_System_String_"></a> AddArcFromCenter\(ComWrapper<ICadApiSketch\>, double, double, double, double, double, bool, string\)

Arc from centre (cx, cy) with radius r, from startAngle to endAngle
(degrees). <code>false</code> constructs counter-clockwise; <code>true</code>
constructs clockwise.

```csharp
public static ComWrapper<ICadApiArc> AddArcFromCenter(this ComWrapper<ICadApiSketch> sketchCom, double cx, double cy, double r, double startAngle, double endAngle, bool clockwise, string id = "")
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

`cx` [double](https://learn.microsoft.com/dotnet/api/system.double)

`cy` [double](https://learn.microsoft.com/dotnet/api/system.double)

`r` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`endAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`clockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiArc](CADAPI.Model.ICadApiArc.md)\>

### <a id="CADAPI_DotnetHelper_SketchHelper_AddArcSlot_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_"></a> AddArcSlot\(ComWrapper<ICadApiSketch\>, double, double, double, double, double, double, double, double\)

Circular (arc) slot. Guiding arc: (x1,y1)→(x2,y2), centre (cx,cy), radius arcR.
Cap radius slotR = half slot width. Requires arcR &gt; slotR.

```csharp
public static void AddArcSlot(this ComWrapper<ICadApiSketch> sketchCom, double x1, double y1, double x2, double y2, double cx, double cy, double arcR, double slotR)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`cx` [double](https://learn.microsoft.com/dotnet/api/system.double)

`cy` [double](https://learn.microsoft.com/dotnet/api/system.double)

`arcR` [double](https://learn.microsoft.com/dotnet/api/system.double)

`slotR` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_DotnetHelper_SketchHelper_AddCircle_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__System_Double_System_Double_System_Double_System_String_"></a> AddCircle\(ComWrapper<ICadApiSketch\>, double, double, double, string\)

```csharp
public static ComWrapper<ICadApiArc> AddCircle(this ComWrapper<ICadApiSketch> sketchCom, double cx, double cy, double r, string id = "")
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

`cx` [double](https://learn.microsoft.com/dotnet/api/system.double)

`cy` [double](https://learn.microsoft.com/dotnet/api/system.double)

`r` [double](https://learn.microsoft.com/dotnet/api/system.double)

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiArc](CADAPI.Model.ICadApiArc.md)\>

### <a id="CADAPI_DotnetHelper_SketchHelper_AddLine_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__System_Double_System_Double_System_Double_System_Double_System_String_"></a> AddLine\(ComWrapper<ICadApiSketch\>, double, double, double, double, string\)

```csharp
public static ComWrapper<ICadApiLine> AddLine(this ComWrapper<ICadApiSketch> sketchCom, double x1, double y1, double x2, double y2, string id = "")
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiLine](CADAPI.Model.ICadApiLine.md)\>

### <a id="CADAPI_DotnetHelper_SketchHelper_AddPoint_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__System_Double_System_Double_System_String_"></a> AddPoint\(ComWrapper<ICadApiSketch\>, double, double, string\)

```csharp
public static ComWrapper<ICadApiPoint> AddPoint(this ComWrapper<ICadApiSketch> sketchCom, double x, double y, string id = "")
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiPoint](CADAPI.Model.ICadApiPoint.md)\>

### <a id="CADAPI_DotnetHelper_SketchHelper_AddPolygon_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__System_Double_System_Double_System_Double_System_Int32_"></a> AddPolygon\(ComWrapper<ICadApiSketch\>, double, double, double, int\)

```csharp
public static void AddPolygon(this ComWrapper<ICadApiSketch> sketchCom, double cx, double cy, double r, int sides)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

`cx` [double](https://learn.microsoft.com/dotnet/api/system.double)

`cy` [double](https://learn.microsoft.com/dotnet/api/system.double)

`r` [double](https://learn.microsoft.com/dotnet/api/system.double)

`sides` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADAPI_DotnetHelper_SketchHelper_AddRectangle_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__System_Double_System_Double_System_Double_System_Double_"></a> AddRectangle\(ComWrapper<ICadApiSketch\>, double, double, double, double\)

Axis-aligned rectangle with bottom-left corner at (x, y).

```csharp
public static void AddRectangle(this ComWrapper<ICadApiSketch> sketchCom, double x, double y, double width, double height)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`height` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_DotnetHelper_SketchHelper_AddRectangleFromCenter_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__System_Double_System_Double_System_Double_System_Double_"></a> AddRectangleFromCenter\(ComWrapper<ICadApiSketch\>, double, double, double, double\)

Axis-aligned rectangle centred at (cx, cy).

```csharp
public static void AddRectangleFromCenter(this ComWrapper<ICadApiSketch> sketchCom, double cx, double cy, double width, double height)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

`cx` [double](https://learn.microsoft.com/dotnet/api/system.double)

`cy` [double](https://learn.microsoft.com/dotnet/api/system.double)

`width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`height` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_DotnetHelper_SketchHelper_AddRoundedRectangle_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__System_Double_System_Double_System_Double_System_Double_System_Double_"></a> AddRoundedRectangle\(ComWrapper<ICadApiSketch\>, double, double, double, double, double\)

Axis-aligned rectangle with bottom-left corner at (x, y) and all four
corners rounded with radius <code class="paramref">r</code>. Requires
0 &lt; r &lt;= min(width, height) / 2; at exactly half the shape
degenerates into a slot.

```csharp
public static void AddRoundedRectangle(this ComWrapper<ICadApiSketch> sketchCom, double x, double y, double width, double height, double r)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`height` [double](https://learn.microsoft.com/dotnet/api/system.double)

`r` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_DotnetHelper_SketchHelper_AddSlot_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__System_Double_System_Double_System_Double_System_Double_System_Double_"></a> AddSlot\(ComWrapper<ICadApiSketch\>, double, double, double, double, double\)

```csharp
public static void AddSlot(this ComWrapper<ICadApiSketch> sketchCom, double x1, double y1, double x2, double y2, double r)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`r` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_DotnetHelper_SketchHelper_Area_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketchFace__"></a> Area\(ComWrapper<ICadApiSketchFace\>\)

Signed planar area of the face in the sketch coordinate system.

```csharp
public static double Area(this ComWrapper<ICadApiSketchFace> faceCom)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketchFace](CADAPI.Model.ICadApiSketchFace.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_DotnetHelper_SketchHelper_BaseZ_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketchFace__"></a> BaseZ\(ComWrapper<ICadApiSketchFace\>\)

Z coordinate of the face within the sketch's local coordinate
system. Zero for a face flat on the sketch plane; the sketch's
world-space offset lives separately on the owning sketch.

```csharp
public static double BaseZ(this ComWrapper<ICadApiSketchFace> faceCom)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketchFace](CADAPI.Model.ICadApiSketchFace.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_DotnetHelper_SketchHelper_Contour_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__System_Int32_"></a> Contour\(ComWrapper<ICadApiSketch\>, int\)

```csharp
public static ComWrapper<ICadApiSketchContour> Contour(this ComWrapper<ICadApiSketch> sketchCom, int index)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketchContour](CADAPI.Model.ICadApiSketchContour.md)\>

### <a id="CADAPI_DotnetHelper_SketchHelper_ContourCount_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__"></a> ContourCount\(ComWrapper<ICadApiSketch\>\)

```csharp
public static int ContourCount(this ComWrapper<ICadApiSketch> sketchCom)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADAPI_DotnetHelper_SketchHelper_Contours_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__"></a> Contours\(ComWrapper<ICadApiSketch\>\)

```csharp
public static IEnumerable<ComWrapper<ICadApiSketchContour>> Contours(this ComWrapper<ICadApiSketch> sketchCom)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketchContour](CADAPI.Model.ICadApiSketchContour.md)\>\>

### <a id="CADAPI_DotnetHelper_SketchHelper_DxfLayerNames_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__System_String_"></a> DxfLayerNames\(ComWrapper<ICadApiSketch\>, string\)

Names of all layers declared in a .dxf file, in declaration order. Does
not modify the sketch. Use to discover actual layer names before
calling [Load(ComWrapper\<ICadApiSketch\>, string, IEnumerable\<string\>?)](CADAPI.DotnetHelper.SketchHelper.md#CADAPI_DotnetHelper_SketchHelper_Load_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__System_String_System_Collections_Generic_IEnumerable_System_String__).

```csharp
public static string[] DxfLayerNames(this ComWrapper<ICadApiSketch> sketchCom, string fileName)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)\[\]

### <a id="CADAPI_DotnetHelper_SketchHelper_EnumerateSegments_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__"></a> EnumerateSegments\(ComWrapper<ICadApiSketch\>\)

```csharp
public static IEnumerable<ComWrapper<ICadApiSegment>> EnumerateSegments(this ComWrapper<ICadApiSketch> sketchCom)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSegment](CADAPI.Model.ICadApiSegment.md)\>\>

### <a id="CADAPI_DotnetHelper_SketchHelper_EnumerateSegments_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketchContour__"></a> EnumerateSegments\(ComWrapper<ICadApiSketchContour\>\)

```csharp
public static IEnumerable<ComWrapper<ICadApiSegment>> EnumerateSegments(this ComWrapper<ICadApiSketchContour> contourCom)
```

#### Parameters

`contourCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketchContour](CADAPI.Model.ICadApiSketchContour.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSegment](CADAPI.Model.ICadApiSegment.md)\>\>

### <a id="CADAPI_DotnetHelper_SketchHelper_EnumerateSegments_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketchFace__"></a> EnumerateSegments\(ComWrapper<ICadApiSketchFace\>\)

```csharp
public static IEnumerable<ComWrapper<ICadApiSegment>> EnumerateSegments(this ComWrapper<ICadApiSketchFace> faceCom)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketchFace](CADAPI.Model.ICadApiSketchFace.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSegment](CADAPI.Model.ICadApiSegment.md)\>\>

### <a id="CADAPI_DotnetHelper_SketchHelper_Face_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__System_Int32_"></a> Face\(ComWrapper<ICadApiSketch\>, int\)

```csharp
public static ComWrapper<ICadApiSketchFace> Face(this ComWrapper<ICadApiSketch> sketchCom, int index)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketchFace](CADAPI.Model.ICadApiSketchFace.md)\>

### <a id="CADAPI_DotnetHelper_SketchHelper_FaceCount_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__"></a> FaceCount\(ComWrapper<ICadApiSketch\>\)

```csharp
public static int FaceCount(this ComWrapper<ICadApiSketch> sketchCom)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADAPI_DotnetHelper_SketchHelper_Faces_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__"></a> Faces\(ComWrapper<ICadApiSketch\>\)

```csharp
public static IEnumerable<ComWrapper<ICadApiSketchFace>> Faces(this ComWrapper<ICadApiSketch> sketchCom)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketchFace](CADAPI.Model.ICadApiSketchFace.md)\>\>

### <a id="CADAPI_DotnetHelper_SketchHelper_Feature_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__"></a> Feature\(ComWrapper<ICadApiSketch\>\)

Feature of this sketch in the feature tree: its <code>Id</code> and the
<code>Caption</code> the sketch is shown and saved under.

```csharp
public static ComWrapper<ICadApiFeature> Feature(this ComWrapper<ICadApiSketch> sketchCom)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFeature](CADAPI.Feature.ICadApiFeature.md)\>

### <a id="CADAPI_DotnetHelper_SketchHelper_Load_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__System_String_System_Collections_Generic_IEnumerable_System_String__"></a> Load\(ComWrapper<ICadApiSketch\>, string, IEnumerable<string\>?\)

Replace the sketch contents with geometry loaded from a .gsf or .dxf file.
The file path is resolved by the CAM process. Call <code>Model.Save()</code>
afterwards to publish the changed CAD model.

<code class="paramref">layers</code> selects which DXF layers to import; null or
empty takes the whole file. Names are matched case-insensitively and an
unknown name raises an error instead of yielding an empty sketch. Pass
every layer belonging to one profile — an outer contour and its holes —
in a single call, since each load replaces the sketch contents and a
contour split across filtered-out layers will not close. Layers are only
supported for .dxf.

```csharp
public static void Load(this ComWrapper<ICadApiSketch> sketchCom, string fileName, IEnumerable<string>? layers = null)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`layers` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>?

### <a id="CADAPI_DotnetHelper_SketchHelper_Segment_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__System_Int32_"></a> Segment\(ComWrapper<ICadApiSketch\>, int\)

```csharp
public static ComWrapper<ICadApiSegment> Segment(this ComWrapper<ICadApiSketch> sketchCom, int index)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSegment](CADAPI.Model.ICadApiSegment.md)\>

### <a id="CADAPI_DotnetHelper_SketchHelper_Segment_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketchContour__System_Int32_"></a> Segment\(ComWrapper<ICadApiSketchContour\>, int\)

```csharp
public static ComWrapper<ICadApiSegment> Segment(this ComWrapper<ICadApiSketchContour> contourCom, int index)
```

#### Parameters

`contourCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketchContour](CADAPI.Model.ICadApiSketchContour.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSegment](CADAPI.Model.ICadApiSegment.md)\>

### <a id="CADAPI_DotnetHelper_SketchHelper_Segment_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketchFace__System_Int32_"></a> Segment\(ComWrapper<ICadApiSketchFace\>, int\)

```csharp
public static ComWrapper<ICadApiSegment> Segment(this ComWrapper<ICadApiSketchFace> faceCom, int index)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketchFace](CADAPI.Model.ICadApiSketchFace.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSegment](CADAPI.Model.ICadApiSegment.md)\>

### <a id="CADAPI_DotnetHelper_SketchHelper_SegmentCount_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketch__"></a> SegmentCount\(ComWrapper<ICadApiSketch\>\)

```csharp
public static int SegmentCount(this ComWrapper<ICadApiSketch> sketchCom)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADAPI_DotnetHelper_SketchHelper_SegmentCount_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketchContour__"></a> SegmentCount\(ComWrapper<ICadApiSketchContour\>\)

Number of segments making up the contour.

```csharp
public static int SegmentCount(this ComWrapper<ICadApiSketchContour> contourCom)
```

#### Parameters

`contourCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketchContour](CADAPI.Model.ICadApiSketchContour.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADAPI_DotnetHelper_SketchHelper_SegmentCount_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketchFace__"></a> SegmentCount\(ComWrapper<ICadApiSketchFace\>\)

Number of segments across all loops of the face.

```csharp
public static int SegmentCount(this ComWrapper<ICadApiSketchFace> faceCom)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketchFace](CADAPI.Model.ICadApiSketchFace.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

