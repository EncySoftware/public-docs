# <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper"></a> Class ScadIpcPlaneHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcPlaneHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcPlaneHelper](SCADIPC.DotnetHelper.ScadIpcPlaneHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddAngularDimension_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__SCADAPI_Model_TScadApiAngularDimensionGeometry_"></a> AddAngularDimension\(ComWrapper<IScadIpcPlane\>, TScadApiAngularDimensionGeometry\)

Create an independent native angular dimension in local XY, in one Undo step.

```csharp
public static ComWrapper<IScadIpcObject> AddAngularDimension(this ComWrapper<IScadIpcPlane> source, TScadApiAngularDimensionGeometry geometry)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`geometry` [TScadApiAngularDimensionGeometry](SCADAPI.Model.TScadApiAngularDimensionGeometry.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddArc_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Double_System_Double_System_Double_System_Double_System_Double_"></a> AddArc\(ComWrapper<IScadIpcPlane\>, double, double, double, double, double\)

Create one undoable arc in local XY, in model units. Call UpdateGeometry to synchronize CAM. Angles are radians; 0 &lt; abs(SweepAngle) &lt; 2*pi, positive counterclockwise.

```csharp
public static ComWrapper<IScadIpcObject> AddArc(this ComWrapper<IScadIpcPlane> source, double centerX, double centerY, double radius, double startAngle, double sweepAngle)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`sweepAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddBlock_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockBuilder__System_String_System_Double_System_Double_"></a> AddBlock\(ComWrapper<IScadIpcPlane\>, ComWrapper<IScadIpcBlockBuilder\>?, string, double, double\)

Save an explicit nonempty set from this plane's builder by the native
            block route. Moves the sources into a definition and replaces them with an insertion
            at the local base point, preserving placement. Requires idle/unselected target,
            supported owners and no external dependencies. Name may be empty.
            Success clears the buffer; validation failure retains it and preserves Redo.
            Null, foreign and reloaded builders are rejected before mutation.

```csharp
public static ComWrapper<IScadIpcObject> AddBlock(this ComWrapper<IScadIpcPlane> source, ComWrapper<IScadIpcBlockBuilder>? builder, string name, double baseX, double baseY)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`builder` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockBuilder](SCADIPC.Model.IScadIpcBlockBuilder.md)\>?

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`baseX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`baseY` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddChamfer_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Int64_System_Int64_System_Double_System_Double_System_Double_"></a> AddChamfer\(ComWrapper<IScadIpcPlane\>, long, long, double, double, double\)

Create a native chamfer between two independent line/arc
            objects. X/Y choose the corner and Size is the native chamfer distance.
            The returned object is a top-level chamfer feature.

```csharp
public static ComWrapper<IScadIpcObject> AddChamfer(this ComWrapper<IScadIpcPlane> source, long firstId, long secondId, double x, double y, double size)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`firstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`secondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`size` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddCircle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Double_System_Double_System_Double_"></a> AddCircle\(ComWrapper<IScadIpcPlane\>, double, double, double\)

Create one undoable circle in local XY, in model units. Call UpdateGeometry to synchronize CAM.

```csharp
public static ComWrapper<IScadIpcObject> AddCircle(this ComWrapper<IScadIpcPlane> source, double centerX, double centerY, double radius)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddConstraint_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int64_"></a> AddConstraint\(ComWrapper<IScadIpcPlane\>, TScadApiLinkKind, long, long\)

The link the native link button sets for the chosen pair: parallel, perpendicular, collinear,
            equal and tangent of whole lines, arcs and circles, whichever the button offers for them; a link the pair
            already has is refused, as the button is not offered. The solver moves the free objects, one Undo step.
            A link the solver cannot keep with the locks and the objects outside the pair is refused with "SCAD
            solver refused the link: held by locks or unselected objects", in English as the other refusals, not the
            translated text of the property panel. Refused while a tool is open or the plane has a selection. The
            kernel decides the order a link of a symmetric kind reads back in (a tangent of a line and an arc reads
            with the arc first); AddCreationLink keeps the order of the call; FindLinkBetween finds either.

```csharp
public static ComWrapper<IScadIpcLink> AddConstraint(this ComWrapper<IScadIpcPlane> source, TScadApiLinkKind kind, long firstId, long secondId)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`firstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`secondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddCreationLink_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int32_System_Int64_System_Int32_"></a> AddCreationLink\(ComWrapper<IScadIpcPlane\>, TScadApiLinkKind, long, int, long, int\)

The link as the native snap writes it when an object is drawn, with no solver: nothing moves.
            A link the geometry does not hold is refused, checked as the native snap and the kernel check it:
            coincident points must be equal, a point on center must be at the centre of the arc or circle; an
            equal link is refused, AddConstraint sets it; an axis takes the circle or arc first. A rectangle, a
            profile or another composite second gives its side or segment by its point: a corner of a rectangle its
            side starting there, the middle of a side that side, a vertex of a profile the segment starting there.
            A composite first is the snap of its point as for a drawn one: it takes coincident, point on curve and
            point on center, checks the geometry for the kind asked, then the native snap picks the kind itself
            (coincident at a point of the second, else on it, so point on center gives coincident at the centre);
            every side or segment meeting there gets that link, all read back the same; its point that belongs to
            no part is refused. Off a point of the second, a point already on another object is refused. One Undo
            step. A link with a simple first that is there already comes back as it is, with no change and no step;
            a composite first is the snap again, with a step. Refused while a tool is open or the plane has a
            selection.

```csharp
public static ComWrapper<IScadIpcLink> AddCreationLink(this ComWrapper<IScadIpcPlane> source, TScadApiLinkKind kind, long firstId, int firstPoint, long secondId, int secondPoint)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`firstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`firstPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`secondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`secondPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddDatum_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__"></a> AddDatum\(ComWrapper<IScadIpcPlane\>, ComWrapper<IScadIpcDatumParameters\>?\)

```csharp
public static ComWrapper<IScadIpcObject> AddDatum(this ComWrapper<IScadIpcPlane> source, ComWrapper<IScadIpcDatumParameters>? parameters)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>?

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddFillet_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Int64_System_Int64_System_Double_System_Double_System_Double_"></a> AddFillet\(ComWrapper<IScadIpcPlane\>, long, long, double, double, double\)

Create a native fillet between two independent line/arc
            objects. X/Y choose the corner and Size is the native radius.

```csharp
public static ComWrapper<IScadIpcObject> AddFillet(this ComWrapper<IScadIpcPlane> source, long firstId, long secondId, double x, double y, double size)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`firstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`secondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`size` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddFunctionProfile_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_String_System_String_System_Double_System_Double_System_Int32_System_Boolean_System_Double_System_Double_System_Double_"></a> AddFunctionProfile\(ComWrapper<IScadIpcPlane\>, string, string, double, double, int, bool, double, double, double\)

Create a native function profile from two expressions of t.
            In Polar mode expressions mean radius and angle (degrees). Rotation is radians.
            Steps: 1..10000; each expression: 1..4096 characters; distinct ArgumentMinimum and ArgumentMaximum.

```csharp
public static ComWrapper<IScadIpcObject> AddFunctionProfile(this ComWrapper<IScadIpcPlane> source, string expressionX, string expressionY, double argumentMinimum, double argumentMaximum, int steps, bool polar, double insertX, double insertY, double rotation)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`expressionX` [string](https://learn.microsoft.com/dotnet/api/system.string)

`expressionY` [string](https://learn.microsoft.com/dotnet/api/system.string)

`argumentMinimum` [double](https://learn.microsoft.com/dotnet/api/system.double)

`argumentMaximum` [double](https://learn.microsoft.com/dotnet/api/system.double)

`steps` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`polar` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`insertX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`insertY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`rotation` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddHatch_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__SCADAPI_Model_TScadApiHatchGeometry_"></a> AddHatch\(ComWrapper<IScadIpcPlane\>, TScadApiHatchGeometry\)

Create a native hatch in one Undo step. Detects a boundary in this
            plane from its interior seed. Does not accept export or publish CAM geometry.

```csharp
public static ComWrapper<IScadIpcObject> AddHatch(this ComWrapper<IScadIpcPlane> source, TScadApiHatchGeometry geometry)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`geometry` [TScadApiHatchGeometry](SCADAPI.Model.TScadApiHatchGeometry.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddLeader_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__"></a> AddLeader\(ComWrapper<IScadIpcPlane\>, ComWrapper<IScadIpcLeaderParameters\>?\)

```csharp
public static ComWrapper<IScadIpcObject> AddLeader(this ComWrapper<IScadIpcPlane> source, ComWrapper<IScadIpcLeaderParameters>? parameters)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>?

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddLine_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Double_System_Double_System_Double_System_Double_"></a> AddLine\(ComWrapper<IScadIpcPlane\>, double, double, double, double\)

Create one undoable line in local XY. Call UpdateGeometry on the model to synchronize CAM.

```csharp
public static ComWrapper<IScadIpcObject> AddLine(this ComWrapper<IScadIpcPlane> source, double x1, double y1, double x2, double y2)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddLinearDimension_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__SCADAPI_Model_TScadApiLinearDimensionGeometry_"></a> AddLinearDimension\(ComWrapper<IScadIpcPlane\>, TScadApiLinearDimensionGeometry\)

Create an independent native linear dimension in local XY, in one Undo step.

```csharp
public static ComWrapper<IScadIpcObject> AddLinearDimension(this ComWrapper<IScadIpcPlane> source, TScadApiLinearDimensionGeometry geometry)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`geometry` [TScadApiLinearDimensionGeometry](SCADAPI.Model.TScadApiLinearDimensionGeometry.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddLock_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int32_"></a> AddLock\(ComWrapper<IScadIpcPlane\>, TScadApiLinkKind, long, int\)

The native lock button of the property panel, one Undo step, with the locks the lock glyphs of
            the object offer: a line the X and Y of its ends, its length and angle; an arc the X and Y of its centre
            and ends, its radius; a circle the X and Y of its centre and of its points at 0, 90, 180 and 270 degrees,
            its radius; a rectangle the X and Y of its corners, its width, height and angle. Any other kind or point
            is refused: the middle of a line or an arc, the centre and the middles of the sides of a rectangle.
            Every lock of a point, a dimension, a spiral, a function profile, a spline and a profile is refused: the
            kernel has no lock glyph list for them. Their locks set in the editor are read, not set through the API.
            A lock of the X or Y of a point also locks that point of the objects whose point is at the same place
            within 1e-5, the tolerance of point equality, with no catch distance of the cursor: a neighbour 0.001
            away gets no lock. A value lock takes point 0. A lock the object already has comes back as it is, with
            no change and no step. Refused while a tool is open or the plane has a selection.

```csharp
public static ComWrapper<IScadIpcLink> AddLock(this ComWrapper<IScadIpcPlane> source, TScadApiLinkKind kind, long objectId, int point)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`objectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`point` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddPoint_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Double_System_Double_"></a> AddPoint\(ComWrapper<IScadIpcPlane\>, double, double\)

Create one undoable point in local XY, in model units. Call UpdateGeometry to synchronize CAM.

```csharp
public static ComWrapper<IScadIpcObject> AddPoint(this ComWrapper<IScadIpcPlane> source, double x, double y)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddProfile_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcProfileGeometry__"></a> AddProfile\(ComWrapper<IScadIpcPlane\>, ComWrapper<IScadIpcProfileGeometry\>?\)

```csharp
public static ComWrapper<IScadIpcObject> AddProfile(this ComWrapper<IScadIpcPlane> source, ComWrapper<IScadIpcProfileGeometry>? geometry)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`geometry` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfileGeometry](SCADIPC.Model.IScadIpcProfileGeometry.md)\>?

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddRadialDimension_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__SCADAPI_Model_TScadApiRadialDimensionGeometry_"></a> AddRadialDimension\(ComWrapper<IScadIpcPlane\>, TScadApiRadialDimensionGeometry\)

Create an independent native radial dimension in local XY, in one Undo step.

```csharp
public static ComWrapper<IScadIpcObject> AddRadialDimension(this ComWrapper<IScadIpcPlane> source, TScadApiRadialDimensionGeometry geometry)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`geometry` [TScadApiRadialDimensionGeometry](SCADAPI.Model.TScadApiRadialDimensionGeometry.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddRectangle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Double_System_Double_System_Double_System_Double_System_Double_"></a> AddRectangle\(ComWrapper<IScadIpcPlane\>, double, double, double, double, double\)

```csharp
public static ComWrapper<IScadIpcObject> AddRectangle(this ComWrapper<IScadIpcPlane> source, double x, double y, double width, double height, double angle)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`height` [double](https://learn.microsoft.com/dotnet/api/system.double)

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddRoughness_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__"></a> AddRoughness\(ComWrapper<IScadIpcPlane\>, ComWrapper<IScadIpcRoughnessParameters\>?\)

```csharp
public static ComWrapper<IScadIpcObject> AddRoughness(this ComWrapper<IScadIpcPlane> source, ComWrapper<IScadIpcRoughnessParameters>? parameters)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>?

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddSpiral_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Int32_System_Boolean_System_Double_"></a> AddSpiral\(ComWrapper<IScadIpcPlane\>, double, double, double, double, double, double, int, bool, double\)

Create an Archimedean spiral using the native builder, in local XY.
            Loops: 1..1000; Deviation: (0,1E7]. Endpoints must be distinct.

```csharp
public static ComWrapper<IScadIpcObject> AddSpiral(this ComWrapper<IScadIpcPlane> source, double centerX, double centerY, double startX, double startY, double endX, double endY, int loops, bool counterClockwise, double deviation)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`endX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`endY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`loops` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`counterClockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`deviation` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddSpline_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSplineGeometry__System_Boolean_System_Double_System_Double_System_Double_"></a> AddSpline\(ComWrapper<IScadIpcPlane\>, ComWrapper<IScadIpcSplineGeometry\>?, bool, double, double, double\)

Create a native point spline. Geometry contains at least two
            points for an open spline and at least three for a closed spline.
            ApproximationTolerance is positive and finite, in model units; boundary angles are radians.

```csharp
public static ComWrapper<IScadIpcObject> AddSpline(this ComWrapper<IScadIpcPlane> source, ComWrapper<IScadIpcSplineGeometry>? geometry, bool closed, double approximationTolerance, double inAngle, double outAngle)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`geometry` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSplineGeometry](SCADIPC.Model.IScadIpcSplineGeometry.md)\>?

`closed` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`approximationTolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`inAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`outAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddText_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__"></a> AddText\(ComWrapper<IScadIpcPlane\>, ComWrapper<IScadIpcTextParameters\>?\)

Create independent native text from a copied parameter buffer in local XY, in one Undo step.
            Returns the common object; use AsText to access individual text properties.
            Does not accept export or publish CAM geometry.

```csharp
public static ComWrapper<IScadIpcObject> AddText(this ComWrapper<IScadIpcPlane> source, ComWrapper<IScadIpcTextParameters>? parameters)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>?

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_AddToleranceFrame_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__"></a> AddToleranceFrame\(ComWrapper<IScadIpcPlane\>, ComWrapper<IScadIpcToleranceFrameParameters\>?\)

```csharp
public static ComWrapper<IScadIpcObject> AddToleranceFrame(this ComWrapper<IScadIpcPlane> source, ComWrapper<IScadIpcToleranceFrameParameters>? parameters)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>?

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_CopyObject_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Int64_System_String_"></a> CopyObject\(ComWrapper<IScadIpcPlane\>, long, string\)

Copy a supported independent owner within this plane with new owner/part IDs.
            An empty name uses the native copy name; unsupported kinds and owned parts are rejected.

```csharp
public static ComWrapper<IScadIpcObject> CopyObject(this ComWrapper<IScadIpcPlane> source, long id, string name)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_CreateBlockBuilder_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__"></a> CreateBlockBuilder\(ComWrapper<IScadIpcPlane\>\)

Prepare an explicit source list for native block creation.

```csharp
public static ComWrapper<IScadIpcBlockBuilder> CreateBlockBuilder(this ComWrapper<IScadIpcPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockBuilder](SCADIPC.Model.IScadIpcBlockBuilder.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_CreateDatumParameters_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__"></a> CreateDatumParameters\(ComWrapper<IScadIpcPlane\>\)

Create detached Datum parameters. Does not change geometry or history.
            The buffer is independent of this plane and can be reused for another live plane.

```csharp
public static ComWrapper<IScadIpcDatumParameters> CreateDatumParameters(this ComWrapper<IScadIpcPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_CreateLeaderParameters_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__"></a> CreateLeaderParameters\(ComWrapper<IScadIpcPlane\>\)

Create detached Leader parameters. Does not change geometry or history.
            The buffer is independent of this plane and can be reused for another live plane.

```csharp
public static ComWrapper<IScadIpcLeaderParameters> CreateLeaderParameters(this ComWrapper<IScadIpcPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_CreateProfileGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__"></a> CreateProfileGeometry\(ComWrapper<IScadIpcPlane\>\)

```csharp
public static ComWrapper<IScadIpcProfileGeometry> CreateProfileGeometry(this ComWrapper<IScadIpcPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfileGeometry](SCADIPC.Model.IScadIpcProfileGeometry.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_CreateRoughnessParameters_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__"></a> CreateRoughnessParameters\(ComWrapper<IScadIpcPlane\>\)

Create detached Roughness parameters. Does not change geometry or history.
            The buffer is independent of this plane and can be reused for another live plane.

```csharp
public static ComWrapper<IScadIpcRoughnessParameters> CreateRoughnessParameters(this ComWrapper<IScadIpcPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_CreateSplineGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__"></a> CreateSplineGeometry\(ComWrapper<IScadIpcPlane\>\)

Create an empty detached buffer of plane-local spline control points.
            Filling the buffer does not change the drawing or create Undo steps.
            Pass it to AddSpline or IScadApiSpline.SetGeometry to create or edit a spline.

```csharp
public static ComWrapper<IScadIpcSplineGeometry> CreateSplineGeometry(this ComWrapper<IScadIpcPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSplineGeometry](SCADIPC.Model.IScadIpcSplineGeometry.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_CreateTextParameters_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__"></a> CreateTextParameters\(ComWrapper<IScadIpcPlane\>\)

Create detached Text parameters. Does not change geometry or history.
            The buffer is independent of this plane and can be reused for another live plane.

```csharp
public static ComWrapper<IScadIpcTextParameters> CreateTextParameters(this ComWrapper<IScadIpcPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_CreateToleranceFrameParameters_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__"></a> CreateToleranceFrameParameters\(ComWrapper<IScadIpcPlane\>\)

Create detached ToleranceFrame parameters. Does not change geometry or history.
            The buffer is independent of this plane and can be reused for another live plane.

```csharp
public static ComWrapper<IScadIpcToleranceFrameParameters> CreateToleranceFrameParameters(this ComWrapper<IScadIpcPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_DeleteLink_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Int64_"></a> DeleteLink\(ComWrapper<IScadIpcPlane\>, long\)

The X of the native Links tab: the user link with this drawing-local ID of this plane alone, one
            Undo step. An ID the plane has not (a link already gone, of another plane or drawing) is an error, as
            DeleteObject of a missing ID is. Refused while a tool is open or the plane has a selection.

```csharp
public static void DeleteLink(this ComWrapper<IScadIpcPlane> source, long linkId)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`linkId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_DeleteObject_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Int64_"></a> DeleteObject\(ComWrapper<IScadIpcPlane\>, long\)

Delete an independent object by drawing-local ID in this plane through its native history route.
            Missing IDs, owned parts and unsupported kinds report an error.

```csharp
public static void DeleteObject(this ComWrapper<IScadIpcPlane> source, long id)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_FindLink_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Int64_"></a> FindLink\(ComWrapper<IScadIpcPlane\>, long\)

The user link with this drawing-local ID; null with success if the plane has none.

```csharp
public static ComWrapper<IScadIpcLink> FindLink(this ComWrapper<IScadIpcPlane> source, long linkId)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`linkId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_FindLinkBetween_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int32_System_Int64_System_Int32_"></a> FindLinkBetween\(ComWrapper<IScadIpcPlane\>, TScadApiLinkKind, long, int, long, int\)

The user link of this kind between these participants, in either order for parallel,
            perpendicular, collinear, equal, tangent and coincident, whatever order the link reads back in; a lock
            has SecondId -1; points of a composite at one place are taken as one. Null with success if there is
            none.

```csharp
public static ComWrapper<IScadIpcLink> FindLinkBetween(this ComWrapper<IScadIpcPlane> source, TScadApiLinkKind kind, long firstId, int firstPoint, long secondId, int secondPoint)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`firstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`firstPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`secondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`secondPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_FindObject_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Int64_"></a> FindObject\(ComWrapper<IScadIpcPlane\>, long\)

Find by drawing-local ID in this plane; null with success if absent. An invalid plane reports an error.

```csharp
public static ComWrapper<IScadIpcObject> FindObject(this ComWrapper<IScadIpcPlane> source, long id)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__"></a> GetInfo\(ComWrapper<IScadIpcPlane\>\)

```csharp
public static TScadApiPlaneInfo GetInfo(this ComWrapper<IScadIpcPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

#### Returns

 [TScadApiPlaneInfo](SCADAPI.Model.TScadApiPlaneInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_GetLink_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Int64_System_Int32_"></a> GetLink\(ComWrapper<IScadIpcPlane\>, long, int\)

A user link of the object by zero-based index, as GetLinkCount counts them; ObjectId -1 for the
            links of the plane. An index out of range is an error.

```csharp
public static ComWrapper<IScadIpcLink> GetLink(this ComWrapper<IScadIpcPlane> source, long objectId, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`objectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_GetLinkCount_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Int64_"></a> GetLinkCount\(ComWrapper<IScadIpcPlane\>, long\)

The number of user links of the object; ObjectId -1 counts every user link of the plane.
            A missing object and a part of a composite are errors.

```csharp
public static int GetLinkCount(this ComWrapper<IScadIpcPlane> source, long objectId)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`objectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_GetMatrix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__"></a> GetMatrix\(ComWrapper<IScadIpcPlane\>\)

Saved finite right-handed rigid transform, including when the plane is hidden. No Undo step.

```csharp
public static TST3DMatrix GetMatrix(this ComWrapper<IScadIpcPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_GetName_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__"></a> GetName\(ComWrapper<IScadIpcPlane\>\)

Native name; read it after assignment to obtain the accepted unique name.

```csharp
public static string GetName(this ComWrapper<IScadIpcPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_GetObject_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Int32_"></a> GetObject\(ComWrapper<IScadIpcPlane\>, int\)

Get an object by zero-based index in the current full plane list.

```csharp
public static ComWrapper<IScadIpcObject> GetObject(this ComWrapper<IScadIpcPlane> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_GetObjectCount_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__"></a> GetObjectCount\(ComWrapper<IScadIpcPlane\>\)

Full live plane list, including hidden, non-exported and owned objects. Do not mutate while enumerating by index.

```csharp
public static int GetObjectCount(this ComWrapper<IScadIpcPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_GetSnapEnabled_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__"></a> GetSnapEnabled\(ComWrapper<IScadIpcPlane\>\)

Native editor snap setting. No Undo step.

```csharp
public static bool GetSnapEnabled(this ComWrapper<IScadIpcPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_GetVisible_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__"></a> GetVisible\(ComWrapper<IScadIpcPlane\>\)

Native editor visibility. No Undo step.

```csharp
public static bool GetVisible(this ComWrapper<IScadIpcPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_SetMatrix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__STTypes_TST3DMatrix_"></a> SetMatrix\(ComWrapper<IScadIpcPlane\>, TST3DMatrix\)

Saved finite right-handed rigid transform, including when the plane is hidden. No Undo step.

```csharp
public static void SetMatrix(this ComWrapper<IScadIpcPlane> source, TST3DMatrix value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`value` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_SetName_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_String_"></a> SetName\(ComWrapper<IScadIpcPlane\>, string\)

Native name; read it after assignment to obtain the accepted unique name.

```csharp
public static void SetName(this ComWrapper<IScadIpcPlane> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_SetSnapEnabled_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Boolean_"></a> SetSnapEnabled\(ComWrapper<IScadIpcPlane\>, bool\)

Native editor snap setting. No Undo step.

```csharp
public static void SetSnapEnabled(this ComWrapper<IScadIpcPlane> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_SetVisible_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Boolean_"></a> SetVisible\(ComWrapper<IScadIpcPlane\>, bool\)

Native editor visibility. No Undo step.

```csharp
public static void SetVisible(this ComWrapper<IScadIpcPlane> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddAngularDimension_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__SCADAPI_Model_TScadApiAngularDimensionGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddAngularDimension\(ComWrapper<IScadIpcPlane\>, TScadApiAngularDimensionGeometry, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryAddAngularDimension(this ComWrapper<IScadIpcPlane> source, TScadApiAngularDimensionGeometry geometry, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`geometry` [TScadApiAngularDimensionGeometry](SCADAPI.Model.TScadApiAngularDimensionGeometry.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddArc_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Double_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddArc\(ComWrapper<IScadIpcPlane\>, double, double, double, double, double, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryAddArc(this ComWrapper<IScadIpcPlane> source, double centerX, double centerY, double radius, double startAngle, double sweepAngle, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`sweepAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddBlock_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockBuilder__System_String_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddBlock\(ComWrapper<IScadIpcPlane\>, ComWrapper<IScadIpcBlockBuilder\>?, string, double, double, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryAddBlock(this ComWrapper<IScadIpcPlane> source, ComWrapper<IScadIpcBlockBuilder>? builder, string name, double baseX, double baseY, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`builder` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockBuilder](SCADIPC.Model.IScadIpcBlockBuilder.md)\>?

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`baseX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`baseY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddChamfer_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Int64_System_Int64_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddChamfer\(ComWrapper<IScadIpcPlane\>, long, long, double, double, double, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryAddChamfer(this ComWrapper<IScadIpcPlane> source, long firstId, long secondId, double x, double y, double size, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`firstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`secondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`size` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddCircle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddCircle\(ComWrapper<IScadIpcPlane\>, double, double, double, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryAddCircle(this ComWrapper<IScadIpcPlane> source, double centerX, double centerY, double radius, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddConstraint_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddConstraint\(ComWrapper<IScadIpcPlane\>, TScadApiLinkKind, long, long, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcLink> TryAddConstraint(this ComWrapper<IScadIpcPlane> source, TScadApiLinkKind kind, long firstId, long secondId, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`firstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`secondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddCreationLink_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int32_System_Int64_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddCreationLink\(ComWrapper<IScadIpcPlane\>, TScadApiLinkKind, long, int, long, int, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcLink> TryAddCreationLink(this ComWrapper<IScadIpcPlane> source, TScadApiLinkKind kind, long firstId, int firstPoint, long secondId, int secondPoint, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`firstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`firstPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`secondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`secondPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddDatum_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryAddDatum\(ComWrapper<IScadIpcPlane\>, ComWrapper<IScadIpcDatumParameters\>?, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryAddDatum(this ComWrapper<IScadIpcPlane> source, ComWrapper<IScadIpcDatumParameters>? parameters, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>?

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddFillet_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Int64_System_Int64_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddFillet\(ComWrapper<IScadIpcPlane\>, long, long, double, double, double, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryAddFillet(this ComWrapper<IScadIpcPlane> source, long firstId, long secondId, double x, double y, double size, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`firstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`secondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`size` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddFunctionProfile_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_String_System_String_System_Double_System_Double_System_Int32_System_Boolean_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddFunctionProfile\(ComWrapper<IScadIpcPlane\>, string, string, double, double, int, bool, double, double, double, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryAddFunctionProfile(this ComWrapper<IScadIpcPlane> source, string expressionX, string expressionY, double argumentMinimum, double argumentMaximum, int steps, bool polar, double insertX, double insertY, double rotation, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`expressionX` [string](https://learn.microsoft.com/dotnet/api/system.string)

`expressionY` [string](https://learn.microsoft.com/dotnet/api/system.string)

`argumentMinimum` [double](https://learn.microsoft.com/dotnet/api/system.double)

`argumentMaximum` [double](https://learn.microsoft.com/dotnet/api/system.double)

`steps` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`polar` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`insertX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`insertY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`rotation` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddHatch_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__SCADAPI_Model_TScadApiHatchGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddHatch\(ComWrapper<IScadIpcPlane\>, TScadApiHatchGeometry, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryAddHatch(this ComWrapper<IScadIpcPlane> source, TScadApiHatchGeometry geometry, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`geometry` [TScadApiHatchGeometry](SCADAPI.Model.TScadApiHatchGeometry.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddLeader_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryAddLeader\(ComWrapper<IScadIpcPlane\>, ComWrapper<IScadIpcLeaderParameters\>?, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryAddLeader(this ComWrapper<IScadIpcPlane> source, ComWrapper<IScadIpcLeaderParameters>? parameters, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>?

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddLine_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddLine\(ComWrapper<IScadIpcPlane\>, double, double, double, double, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryAddLine(this ComWrapper<IScadIpcPlane> source, double x1, double y1, double x2, double y2, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddLinearDimension_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__SCADAPI_Model_TScadApiLinearDimensionGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddLinearDimension\(ComWrapper<IScadIpcPlane\>, TScadApiLinearDimensionGeometry, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryAddLinearDimension(this ComWrapper<IScadIpcPlane> source, TScadApiLinearDimensionGeometry geometry, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`geometry` [TScadApiLinearDimensionGeometry](SCADAPI.Model.TScadApiLinearDimensionGeometry.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddLock_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddLock\(ComWrapper<IScadIpcPlane\>, TScadApiLinkKind, long, int, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcLink> TryAddLock(this ComWrapper<IScadIpcPlane> source, TScadApiLinkKind kind, long objectId, int point, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`objectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`point` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddPoint_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddPoint\(ComWrapper<IScadIpcPlane\>, double, double, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryAddPoint(this ComWrapper<IScadIpcPlane> source, double x, double y, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddProfile_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcProfileGeometry__CAMAPI_ResultStatus_TResultStatus__"></a> TryAddProfile\(ComWrapper<IScadIpcPlane\>, ComWrapper<IScadIpcProfileGeometry\>?, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryAddProfile(this ComWrapper<IScadIpcPlane> source, ComWrapper<IScadIpcProfileGeometry>? geometry, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`geometry` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfileGeometry](SCADIPC.Model.IScadIpcProfileGeometry.md)\>?

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddRadialDimension_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__SCADAPI_Model_TScadApiRadialDimensionGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddRadialDimension\(ComWrapper<IScadIpcPlane\>, TScadApiRadialDimensionGeometry, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryAddRadialDimension(this ComWrapper<IScadIpcPlane> source, TScadApiRadialDimensionGeometry geometry, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`geometry` [TScadApiRadialDimensionGeometry](SCADAPI.Model.TScadApiRadialDimensionGeometry.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddRectangle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Double_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddRectangle\(ComWrapper<IScadIpcPlane\>, double, double, double, double, double, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryAddRectangle(this ComWrapper<IScadIpcPlane> source, double x, double y, double width, double height, double angle, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`height` [double](https://learn.microsoft.com/dotnet/api/system.double)

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddRoughness_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRoughnessParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryAddRoughness\(ComWrapper<IScadIpcPlane\>, ComWrapper<IScadIpcRoughnessParameters\>?, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryAddRoughness(this ComWrapper<IScadIpcPlane> source, ComWrapper<IScadIpcRoughnessParameters>? parameters, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>?

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddSpiral_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Int32_System_Boolean_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddSpiral\(ComWrapper<IScadIpcPlane\>, double, double, double, double, double, double, int, bool, double, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryAddSpiral(this ComWrapper<IScadIpcPlane> source, double centerX, double centerY, double startX, double startY, double endX, double endY, int loops, bool counterClockwise, double deviation, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`endX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`endY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`loops` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`counterClockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`deviation` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddSpline_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSplineGeometry__System_Boolean_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddSpline\(ComWrapper<IScadIpcPlane\>, ComWrapper<IScadIpcSplineGeometry\>?, bool, double, double, double, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryAddSpline(this ComWrapper<IScadIpcPlane> source, ComWrapper<IScadIpcSplineGeometry>? geometry, bool closed, double approximationTolerance, double inAngle, double outAngle, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`geometry` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSplineGeometry](SCADIPC.Model.IScadIpcSplineGeometry.md)\>?

`closed` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`approximationTolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`inAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`outAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddText_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryAddText\(ComWrapper<IScadIpcPlane\>, ComWrapper<IScadIpcTextParameters\>?, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryAddText(this ComWrapper<IScadIpcPlane> source, ComWrapper<IScadIpcTextParameters>? parameters, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>?

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryAddToleranceFrame_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryAddToleranceFrame\(ComWrapper<IScadIpcPlane\>, ComWrapper<IScadIpcToleranceFrameParameters\>?, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryAddToleranceFrame(this ComWrapper<IScadIpcPlane> source, ComWrapper<IScadIpcToleranceFrameParameters>? parameters, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>?

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryCopyObject_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Int64_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TryCopyObject\(ComWrapper<IScadIpcPlane\>, long, string, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryCopyObject(this ComWrapper<IScadIpcPlane> source, long id, string name, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryCreateBlockBuilder_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateBlockBuilder\(ComWrapper<IScadIpcPlane\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcBlockBuilder> TryCreateBlockBuilder(this ComWrapper<IScadIpcPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockBuilder](SCADIPC.Model.IScadIpcBlockBuilder.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryCreateDatumParameters_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateDatumParameters\(ComWrapper<IScadIpcPlane\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcDatumParameters> TryCreateDatumParameters(this ComWrapper<IScadIpcPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryCreateLeaderParameters_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateLeaderParameters\(ComWrapper<IScadIpcPlane\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcLeaderParameters> TryCreateLeaderParameters(this ComWrapper<IScadIpcPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryCreateProfileGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateProfileGeometry\(ComWrapper<IScadIpcPlane\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcProfileGeometry> TryCreateProfileGeometry(this ComWrapper<IScadIpcPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfileGeometry](SCADIPC.Model.IScadIpcProfileGeometry.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryCreateRoughnessParameters_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateRoughnessParameters\(ComWrapper<IScadIpcPlane\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcRoughnessParameters> TryCreateRoughnessParameters(this ComWrapper<IScadIpcPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryCreateSplineGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateSplineGeometry\(ComWrapper<IScadIpcPlane\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcSplineGeometry> TryCreateSplineGeometry(this ComWrapper<IScadIpcPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSplineGeometry](SCADIPC.Model.IScadIpcSplineGeometry.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryCreateTextParameters_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateTextParameters\(ComWrapper<IScadIpcPlane\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcTextParameters> TryCreateTextParameters(this ComWrapper<IScadIpcPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryCreateToleranceFrameParameters_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateToleranceFrameParameters\(ComWrapper<IScadIpcPlane\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcToleranceFrameParameters> TryCreateToleranceFrameParameters(this ComWrapper<IScadIpcPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryDeleteLink_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryDeleteLink\(ComWrapper<IScadIpcPlane\>, long, out TResultStatus\)

```csharp
public static void TryDeleteLink(this ComWrapper<IScadIpcPlane> source, long linkId, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`linkId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryDeleteObject_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryDeleteObject\(ComWrapper<IScadIpcPlane\>, long, out TResultStatus\)

```csharp
public static void TryDeleteObject(this ComWrapper<IScadIpcPlane> source, long id, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryFindLink_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryFindLink\(ComWrapper<IScadIpcPlane\>, long, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcLink> TryFindLink(this ComWrapper<IScadIpcPlane> source, long linkId, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`linkId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryFindLinkBetween_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int32_System_Int64_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryFindLinkBetween\(ComWrapper<IScadIpcPlane\>, TScadApiLinkKind, long, int, long, int, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcLink> TryFindLinkBetween(this ComWrapper<IScadIpcPlane> source, TScadApiLinkKind kind, long firstId, int firstPoint, long secondId, int secondPoint, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`firstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`firstPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`secondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`secondPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryFindObject_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryFindObject\(ComWrapper<IScadIpcPlane\>, long, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryFindObject(this ComWrapper<IScadIpcPlane> source, long id, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadIpcPlane\>, out TResultStatus\)

```csharp
public static TScadApiPlaneInfo TryGetInfo(this ComWrapper<IScadIpcPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiPlaneInfo](SCADAPI.Model.TScadApiPlaneInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryGetLink_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Int64_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetLink\(ComWrapper<IScadIpcPlane\>, long, int, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcLink> TryGetLink(this ComWrapper<IScadIpcPlane> source, long objectId, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`objectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryGetLinkCount_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetLinkCount\(ComWrapper<IScadIpcPlane\>, long, out TResultStatus\)

```csharp
public static int TryGetLinkCount(this ComWrapper<IScadIpcPlane> source, long objectId, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`objectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryGetMatrix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetMatrix\(ComWrapper<IScadIpcPlane\>, out TResultStatus\)

```csharp
public static TST3DMatrix TryGetMatrix(this ComWrapper<IScadIpcPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryGetName_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetName\(ComWrapper<IScadIpcPlane\>, out TResultStatus\)

```csharp
public static string TryGetName(this ComWrapper<IScadIpcPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryGetObject_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetObject\(ComWrapper<IScadIpcPlane\>, int, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryGetObject(this ComWrapper<IScadIpcPlane> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryGetObjectCount_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetObjectCount\(ComWrapper<IScadIpcPlane\>, out TResultStatus\)

```csharp
public static int TryGetObjectCount(this ComWrapper<IScadIpcPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryGetSnapEnabled_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSnapEnabled\(ComWrapper<IScadIpcPlane\>, out TResultStatus\)

```csharp
public static bool TryGetSnapEnabled(this ComWrapper<IScadIpcPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TryGetVisible_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetVisible\(ComWrapper<IScadIpcPlane\>, out TResultStatus\)

```csharp
public static bool TryGetVisible(this ComWrapper<IScadIpcPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TrySetMatrix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__STTypes_TST3DMatrix_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetMatrix\(ComWrapper<IScadIpcPlane\>, TST3DMatrix, out TResultStatus\)

```csharp
public static void TrySetMatrix(this ComWrapper<IScadIpcPlane> source, TST3DMatrix value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`value` [TST3DMatrix](STTypes.TST3DMatrix.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TrySetName_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetName\(ComWrapper<IScadIpcPlane\>, string, out TResultStatus\)

```csharp
public static void TrySetName(this ComWrapper<IScadIpcPlane> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TrySetSnapEnabled_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetSnapEnabled\(ComWrapper<IScadIpcPlane\>, bool, out TResultStatus\)

```csharp
public static void TrySetSnapEnabled(this ComWrapper<IScadIpcPlane> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcPlaneHelper_TrySetVisible_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPlane__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetVisible\(ComWrapper<IScadIpcPlane\>, bool, out TResultStatus\)

```csharp
public static void TrySetVisible(this ComWrapper<IScadIpcPlane> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

