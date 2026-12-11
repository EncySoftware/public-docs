# <a id="CADIPC_DotnetHelper_CadApiSketchHelper"></a> Class CadApiSketchHelper

Namespace: [CADIPC.DotnetHelper](CADIPC.DotnetHelper.md)  
Assembly: CADIPC.DotnetHelper.dll  

Helper extensions for [ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md).

```csharp
public static class CadApiSketchHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CadApiSketchHelper](CADIPC.DotnetHelper.CadApiSketchHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_AddArc_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_String_"></a> AddArc\(ComWrapper<ICadIpcSketch\>, double, double, double, double, double, double, double, string\)

Add a counter-clockwise arc. Dispose the returned wrapper.

```csharp
public static ComWrapper<ICadIpcArc> AddArc(this ComWrapper<ICadIpcSketch> sketch, double x1, double y1, double x2, double y2, double cx, double cy, double r, string id = "")
```

#### Parameters

`sketch` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`cx` [double](https://learn.microsoft.com/dotnet/api/system.double)

`cy` [double](https://learn.microsoft.com/dotnet/api/system.double)

`r` [double](https://learn.microsoft.com/dotnet/api/system.double)

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcArc](CADIPC.Model.ICadIpcArc.md)\>

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_AddArc_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Boolean_System_String_"></a> AddArc\(ComWrapper<ICadIpcSketch\>, double, double, double, double, double, double, double, bool, string\)

Add an arc and return its property snapshot. Supply id to identify it; dispose the returned wrapper.

```csharp
public static ComWrapper<ICadIpcArc> AddArc(this ComWrapper<ICadIpcSketch> sketch, double x1, double y1, double x2, double y2, double cx, double cy, double r, bool clockwise, string id = "")
```

#### Parameters

`sketch` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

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

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcArc](CADIPC.Model.ICadIpcArc.md)\>

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_AddArcFromCenter_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__System_Double_System_Double_System_Double_System_Double_System_Double_System_String_"></a> AddArcFromCenter\(ComWrapper<ICadIpcSketch\>, double, double, double, double, double, string\)

Add a counter-clockwise arc by center and angles in degrees. Dispose the returned property snapshot.

```csharp
public static ComWrapper<ICadIpcArc> AddArcFromCenter(this ComWrapper<ICadIpcSketch> sketch, double cx, double cy, double r, double startAngle, double endAngle, string id = "")
```

#### Parameters

`sketch` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

`cx` [double](https://learn.microsoft.com/dotnet/api/system.double)

`cy` [double](https://learn.microsoft.com/dotnet/api/system.double)

`r` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`endAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcArc](CADIPC.Model.ICadIpcArc.md)\>

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_AddArcFromCenter_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__System_Double_System_Double_System_Double_System_Double_System_Double_System_Boolean_System_String_"></a> AddArcFromCenter\(ComWrapper<ICadIpcSketch\>, double, double, double, double, double, bool, string\)

Add an arc by center and angles in degrees; clockwise selects CW instead of CCW.
Supply id to identify the returned property snapshot; dispose its wrapper.

```csharp
public static ComWrapper<ICadIpcArc> AddArcFromCenter(this ComWrapper<ICadIpcSketch> sketch, double cx, double cy, double r, double startAngle, double endAngle, bool clockwise, string id = "")
```

#### Parameters

`sketch` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

`cx` [double](https://learn.microsoft.com/dotnet/api/system.double)

`cy` [double](https://learn.microsoft.com/dotnet/api/system.double)

`r` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`endAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`clockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcArc](CADIPC.Model.ICadIpcArc.md)\>

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_AddArcSlot_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_"></a> AddArcSlot\(ComWrapper<ICadIpcSketch\>, double, double, double, double, double, double, double, double\)

Add a circular slot along the guiding arc from (x1, y1) to (x2, y2),
centered at (cx, cy) with radius arcR. slotR is half the slot width; arcR must exceed slotR.

```csharp
public static void AddArcSlot(this ComWrapper<ICadIpcSketch> sketch, double x1, double y1, double x2, double y2, double cx, double cy, double arcR, double slotR)
```

#### Parameters

`sketch` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`cx` [double](https://learn.microsoft.com/dotnet/api/system.double)

`cy` [double](https://learn.microsoft.com/dotnet/api/system.double)

`arcR` [double](https://learn.microsoft.com/dotnet/api/system.double)

`slotR` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_AddCircle_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__System_Double_System_Double_System_Double_System_String_"></a> AddCircle\(ComWrapper<ICadIpcSketch\>, double, double, double, string\)

Add a circle and return its property snapshot. Supply id to identify it; dispose the returned wrapper.

```csharp
public static ComWrapper<ICadIpcArc> AddCircle(this ComWrapper<ICadIpcSketch> sketch, double cx, double cy, double r, string id = "")
```

#### Parameters

`sketch` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

`cx` [double](https://learn.microsoft.com/dotnet/api/system.double)

`cy` [double](https://learn.microsoft.com/dotnet/api/system.double)

`r` [double](https://learn.microsoft.com/dotnet/api/system.double)

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcArc](CADIPC.Model.ICadIpcArc.md)\>

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_AddLine_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__System_Double_System_Double_System_Double_System_Double_System_String_"></a> AddLine\(ComWrapper<ICadIpcSketch\>, double, double, double, double, string\)

Add a line and return its property snapshot. Supply id to identify it; dispose the returned wrapper.

```csharp
public static ComWrapper<ICadIpcLine> AddLine(this ComWrapper<ICadIpcSketch> sketch, double x1, double y1, double x2, double y2, string id = "")
```

#### Parameters

`sketch` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcLine](CADIPC.Model.ICadIpcLine.md)\>

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_AddPoint_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__System_Double_System_Double_System_String_"></a> AddPoint\(ComWrapper<ICadIpcSketch\>, double, double, string\)

Add a point and return its property snapshot. Supply id to identify it; dispose the returned wrapper.

```csharp
public static ComWrapper<ICadIpcPoint> AddPoint(this ComWrapper<ICadIpcSketch> sketch, double x, double y, string id = "")
```

#### Parameters

`sketch` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcPoint](CADIPC.Model.ICadIpcPoint.md)\>

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_AddPolygon_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__System_Double_System_Double_System_Double_System_Int32_"></a> AddPolygon\(ComWrapper<ICadIpcSketch\>, double, double, double, int\)

```csharp
public static void AddPolygon(this ComWrapper<ICadIpcSketch> sketchCom, double cx, double cy, double r, int sides)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

`cx` [double](https://learn.microsoft.com/dotnet/api/system.double)

`cy` [double](https://learn.microsoft.com/dotnet/api/system.double)

`r` [double](https://learn.microsoft.com/dotnet/api/system.double)

`sides` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_AddRectangle_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__System_Double_System_Double_System_Double_System_Double_"></a> AddRectangle\(ComWrapper<ICadIpcSketch\>, double, double, double, double\)

Add an axis-aligned rectangle with bottom-left corner at (x, y)
and the given width and height (sketch-local 2D coordinates) via IPC.

```csharp
public static void AddRectangle(this ComWrapper<ICadIpcSketch> sketchCom, double x, double y, double width, double height)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`height` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_AddRectangleFromCenter_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__System_Double_System_Double_System_Double_System_Double_"></a> AddRectangleFromCenter\(ComWrapper<ICadIpcSketch\>, double, double, double, double\)

Add an axis-aligned rectangle centered at (cx, cy) in sketch-local coordinates.

```csharp
public static void AddRectangleFromCenter(this ComWrapper<ICadIpcSketch> sketch, double cx, double cy, double width, double height)
```

#### Parameters

`sketch` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

`cx` [double](https://learn.microsoft.com/dotnet/api/system.double)

`cy` [double](https://learn.microsoft.com/dotnet/api/system.double)

`width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`height` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_AddRoundedRectangle_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__System_Double_System_Double_System_Double_System_Double_System_Double_"></a> AddRoundedRectangle\(ComWrapper<ICadIpcSketch\>, double, double, double, double, double\)

Axis-aligned rectangle with bottom-left corner at (x, y) and all four
corners rounded with radius <code class="paramref">r</code>. Requires
0 &lt; r &lt;= min(width, height) / 2; at exactly half the shape
degenerates into a slot.

```csharp
public static void AddRoundedRectangle(this ComWrapper<ICadIpcSketch> sketch, double x, double y, double width, double height, double r)
```

#### Parameters

`sketch` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`height` [double](https://learn.microsoft.com/dotnet/api/system.double)

`r` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_AddSlot_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__System_Double_System_Double_System_Double_System_Double_System_Double_"></a> AddSlot\(ComWrapper<ICadIpcSketch\>, double, double, double, double, double\)

```csharp
public static void AddSlot(this ComWrapper<ICadIpcSketch> sketchCom, double x1, double y1, double x2, double y2, double r)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`r` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_Contour_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__System_Int32_"></a> Contour\(ComWrapper<ICadIpcSketch\>, int\)

Return the contour at the given zero-based index.

```csharp
public static ComWrapper<ICadIpcSketchContour> Contour(this ComWrapper<ICadIpcSketch> sketchCom, int index)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketchContour](CADIPC.Model.ICadIpcSketchContour.md)\>

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_ContourCount_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__"></a> ContourCount\(ComWrapper<ICadIpcSketch\>\)

Number of closed contours recognised by the constraint solver.

```csharp
public static int ContourCount(this ComWrapper<ICadIpcSketch> sketchCom)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_Contours_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__"></a> Contours\(ComWrapper<ICadIpcSketch\>\)

Enumerate contours. Dispose each returned wrapper.

```csharp
public static IEnumerable<ComWrapper<ICadIpcSketchContour>> Contours(this ComWrapper<ICadIpcSketch> sketchCom)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketchContour](CADIPC.Model.ICadIpcSketchContour.md)\>\>

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_DxfLayerNames_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__System_String_"></a> DxfLayerNames\(ComWrapper<ICadIpcSketch\>, string\)

Names of all layers declared in a .dxf file, in declaration order. Does
not modify the sketch. Use to discover actual layer names before
calling [Load(ComWrapper\<ICadIpcSketch\>, string, IEnumerable\<string\>?)](CADIPC.DotnetHelper.CadApiSketchHelper.md#CADIPC_DotnetHelper_CadApiSketchHelper_Load_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__System_String_System_Collections_Generic_IEnumerable_System_String__).

```csharp
public static string[] DxfLayerNames(this ComWrapper<ICadIpcSketch> sketch, string fileName)
```

#### Parameters

`sketch` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)\[\]

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_EnumerateSegments_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__"></a> EnumerateSegments\(ComWrapper<ICadIpcSketch\>\)

Enumerate segments. Dispose each returned wrapper and keep the geometry unchanged while enumerating.

```csharp
public static IEnumerable<ComWrapper<ICadIpcSegment>> EnumerateSegments(this ComWrapper<ICadIpcSketch> owner)
```

#### Parameters

`owner` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSegment](CADIPC.Model.ICadIpcSegment.md)\>\>

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_Face_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__System_Int32_"></a> Face\(ComWrapper<ICadIpcSketch\>, int\)

Return the face at the given zero-based index.

```csharp
public static ComWrapper<ICadIpcSketchFace> Face(this ComWrapper<ICadIpcSketch> sketchCom, int index)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketchFace](CADIPC.Model.ICadIpcSketchFace.md)\>

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_FaceCount_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__"></a> FaceCount\(ComWrapper<ICadIpcSketch\>\)

```csharp
public static int FaceCount(this ComWrapper<ICadIpcSketch> sketchCom)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_Faces_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__"></a> Faces\(ComWrapper<ICadIpcSketch\>\)

Enumerate faces. Dispose each returned wrapper.

```csharp
public static IEnumerable<ComWrapper<ICadIpcSketchFace>> Faces(this ComWrapper<ICadIpcSketch> sketchCom)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketchFace](CADIPC.Model.ICadIpcSketchFace.md)\>\>

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_Feature_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__"></a> Feature\(ComWrapper<ICadIpcSketch\>\)

Number of closed faces materialised on this sketch.

```csharp
public static ComWrapper<ICadIpcFeature> Feature(this ComWrapper<ICadIpcSketch> sketchCom)
```

#### Parameters

`sketchCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md)\>

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_Load_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__System_String_System_Collections_Generic_IEnumerable_System_String__"></a> Load\(ComWrapper<ICadIpcSketch\>, string, IEnumerable<string\>?\)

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
public static void Load(this ComWrapper<ICadIpcSketch> sketch, string fileName, IEnumerable<string>? layers = null)
```

#### Parameters

`sketch` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`layers` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>?

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_Segment_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__System_Int32_"></a> Segment\(ComWrapper<ICadIpcSketch\>, int\)

Return the segment at the given zero-based index.

```csharp
public static ComWrapper<ICadIpcSegment> Segment(this ComWrapper<ICadIpcSketch> owner, int index)
```

#### Parameters

`owner` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSegment](CADIPC.Model.ICadIpcSegment.md)\>

### <a id="CADIPC_DotnetHelper_CadApiSketchHelper_SegmentCount_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketch__"></a> SegmentCount\(ComWrapper<ICadIpcSketch\>\)

Number of segments exposed by CADAPI; construction points are excluded.

```csharp
public static int SegmentCount(this ComWrapper<ICadIpcSketch> owner)
```

#### Parameters

`owner` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

