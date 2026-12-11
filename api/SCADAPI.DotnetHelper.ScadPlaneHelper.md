# <a id="SCADAPI_DotnetHelper_ScadPlaneHelper"></a> Class ScadPlaneHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

In-process SCAD editing. Call synchronously on the application main thread.
Add methods return the created object; use As* to obtain its typed view.
Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md). Reacquire objects after project reload.

```csharp
public static class ScadPlaneHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadPlaneHelper](SCADAPI.DotnetHelper.ScadPlaneHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddAngularDimension_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__SCADAPI_Model_TScadApiAngularDimensionGeometry_"></a> AddAngularDimension\(ComWrapper<IScadApiPlane\>, TScadApiAngularDimensionGeometry\)

AddAngularDimension using the native typed interface.

```csharp
public static ComWrapper<IScadApiObject> AddAngularDimension(this ComWrapper<IScadApiPlane> source, TScadApiAngularDimensionGeometry geometry)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`geometry` [TScadApiAngularDimensionGeometry](SCADAPI.Model.TScadApiAngularDimensionGeometry.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddArc_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Double_System_Double_System_Double_System_Double_System_Double_"></a> AddArc\(ComWrapper<IScadApiPlane\>, double, double, double, double, double\)

Create one undoable arc in plane-local XY, in model units. Angles are radians; 0 &lt; abs(sweepAngle) &lt; 2*pi, positive counterclockwise.

```csharp
public static ComWrapper<IScadApiObject> AddArc(this ComWrapper<IScadApiPlane> source, double centerX, double centerY, double radius, double startAngle, double sweepAngle)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`sweepAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddBlock_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockBuilder__System_String_System_Double_System_Double_"></a> AddBlock\(ComWrapper<IScadApiPlane\>, ComWrapper<IScadApiBlockBuilder\>, string, double, double\)

Create from this plane's buffer. Success clears it; failure retains it.

```csharp
public static ComWrapper<IScadApiObject> AddBlock(this ComWrapper<IScadApiPlane> source, ComWrapper<IScadApiBlockBuilder> builder, string name, double baseX, double baseY)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`builder` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockBuilder](SCADAPI.Model.IScadApiBlockBuilder.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`baseX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`baseY` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddChamfer_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Int64_System_Int64_System_Double_System_Double_System_Double_"></a> AddChamfer\(ComWrapper<IScadApiPlane\>, long, long, double, double, double\)

Create a native chamfer between two independent line/arc
            objects. X/Y select the corner and size is the native distance.

```csharp
public static ComWrapper<IScadApiObject> AddChamfer(this ComWrapper<IScadApiPlane> source, long firstId, long secondId, double x, double y, double size)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`firstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`secondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`size` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddCircle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Double_System_Double_System_Double_"></a> AddCircle\(ComWrapper<IScadApiPlane\>, double, double, double\)

Create one undoable circle in plane-local XY, in model units.

```csharp
public static ComWrapper<IScadApiObject> AddCircle(this ComWrapper<IScadApiPlane> source, double centerX, double centerY, double radius)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddConstraint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int64_"></a> AddConstraint\(ComWrapper<IScadApiPlane\>, TScadApiLinkKind, long, long\)

The link the native link button sets for the chosen pair of whole objects: the solver moves the free
            objects.

```csharp
public static ComWrapper<IScadApiLink> AddConstraint(this ComWrapper<IScadApiPlane> source, TScadApiLinkKind kind, long firstId, long secondId)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`firstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`secondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddCreationLink_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int32_System_Int64_System_Int32_"></a> AddCreationLink\(ComWrapper<IScadApiPlane\>, TScadApiLinkKind, long, int, long, int\)

The link as the native snap writes it when an object is drawn: nothing moves.

```csharp
public static ComWrapper<IScadApiLink> AddCreationLink(this ComWrapper<IScadApiPlane> source, TScadApiLinkKind kind, long firstId, int firstPoint, long secondId, int secondPoint)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`firstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`firstPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`secondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`secondPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddDatum_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__"></a> AddDatum\(ComWrapper<IScadApiPlane\>, ComWrapper<IScadApiDatumParameters\>\)

AddDatum using the native typed interface.

```csharp
public static ComWrapper<IScadApiObject> AddDatum(this ComWrapper<IScadApiPlane> source, ComWrapper<IScadApiDatumParameters> parameters)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddFillet_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Int64_System_Int64_System_Double_System_Double_System_Double_"></a> AddFillet\(ComWrapper<IScadApiPlane\>, long, long, double, double, double\)

Create a native fillet between two independent line/arc
            objects. X/Y select the corner and size is the native radius.

```csharp
public static ComWrapper<IScadApiObject> AddFillet(this ComWrapper<IScadApiPlane> source, long firstId, long secondId, double x, double y, double size)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`firstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`secondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`size` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddFunctionProfile_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_String_System_String_System_Double_System_Double_System_Int32_System_Boolean_System_Double_System_Double_System_Double_"></a> AddFunctionProfile\(ComWrapper<IScadApiPlane\>, string, string, double, double, int, bool, double, double, double\)

Create a native function profile of t; expressions retain native degree conventions.

```csharp
public static ComWrapper<IScadApiObject> AddFunctionProfile(this ComWrapper<IScadApiPlane> source, string expressionX, string expressionY, double argumentMinimum, double argumentMaximum, int steps, bool polar, double insertX, double insertY, double rotation)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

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

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddHatch_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__SCADAPI_Model_TScadApiHatchGeometry_"></a> AddHatch\(ComWrapper<IScadApiPlane\>, TScadApiHatchGeometry\)

AddHatch through the native typed interface.

```csharp
public static ComWrapper<IScadApiObject> AddHatch(this ComWrapper<IScadApiPlane> source, TScadApiHatchGeometry geometry)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`geometry` [TScadApiHatchGeometry](SCADAPI.Model.TScadApiHatchGeometry.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddLeader_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__"></a> AddLeader\(ComWrapper<IScadApiPlane\>, ComWrapper<IScadApiLeaderParameters\>\)

AddLeader using the native typed interface.

```csharp
public static ComWrapper<IScadApiObject> AddLeader(this ComWrapper<IScadApiPlane> source, ComWrapper<IScadApiLeaderParameters> parameters)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddLine_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Double_System_Double_System_Double_System_Double_"></a> AddLine\(ComWrapper<IScadApiPlane\>, double, double, double, double\)

Create one undoable line in plane-local XY, in model units.

```csharp
public static ComWrapper<IScadApiObject> AddLine(this ComWrapper<IScadApiPlane> plane, double x1, double y1, double x2, double y2)
```

#### Parameters

`plane` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddLinearDimension_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__SCADAPI_Model_TScadApiLinearDimensionGeometry_"></a> AddLinearDimension\(ComWrapper<IScadApiPlane\>, TScadApiLinearDimensionGeometry\)

AddLinearDimension using the native typed interface.

```csharp
public static ComWrapper<IScadApiObject> AddLinearDimension(this ComWrapper<IScadApiPlane> source, TScadApiLinearDimensionGeometry geometry)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`geometry` [TScadApiLinearDimensionGeometry](SCADAPI.Model.TScadApiLinearDimensionGeometry.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddLock_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int32_"></a> AddLock\(ComWrapper<IScadApiPlane\>, TScadApiLinkKind, long, int\)

The native lock button of the property panel; a value lock takes point 0.

```csharp
public static ComWrapper<IScadApiLink> AddLock(this ComWrapper<IScadApiPlane> source, TScadApiLinkKind kind, long objectId, int point)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`objectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`point` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Double_System_Double_"></a> AddPoint\(ComWrapper<IScadApiPlane\>, double, double\)

Create one undoable point in plane-local XY, in model units.

```csharp
public static ComWrapper<IScadApiObject> AddPoint(this ComWrapper<IScadApiPlane> source, double x, double y)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddProfile_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiProfileGeometry__"></a> AddProfile\(ComWrapper<IScadApiPlane\>, ComWrapper<IScadApiProfileGeometry\>\)

```csharp
public static ComWrapper<IScadApiObject> AddProfile(this ComWrapper<IScadApiPlane> source, ComWrapper<IScadApiProfileGeometry> geometry)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`geometry` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfileGeometry](SCADAPI.Model.IScadApiProfileGeometry.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddRadialDimension_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__SCADAPI_Model_TScadApiRadialDimensionGeometry_"></a> AddRadialDimension\(ComWrapper<IScadApiPlane\>, TScadApiRadialDimensionGeometry\)

Create a detached Radius/Diameter/Fillet dimension in one native Undo step.

```csharp
public static ComWrapper<IScadApiObject> AddRadialDimension(this ComWrapper<IScadApiPlane> source, TScadApiRadialDimensionGeometry geometry)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`geometry` [TScadApiRadialDimensionGeometry](SCADAPI.Model.TScadApiRadialDimensionGeometry.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddRectangle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Double_System_Double_System_Double_System_Double_System_Double_"></a> AddRectangle\(ComWrapper<IScadApiPlane\>, double, double, double, double, double\)

```csharp
public static ComWrapper<IScadApiObject> AddRectangle(this ComWrapper<IScadApiPlane> source, double x, double y, double width, double height, double angle)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`height` [double](https://learn.microsoft.com/dotnet/api/system.double)

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddRoughness_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__"></a> AddRoughness\(ComWrapper<IScadApiPlane\>, ComWrapper<IScadApiRoughnessParameters\>\)

AddRoughness using the native typed interface.

```csharp
public static ComWrapper<IScadApiObject> AddRoughness(this ComWrapper<IScadApiPlane> source, ComWrapper<IScadApiRoughnessParameters> parameters)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddSection_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__"></a> AddSection\(ComWrapper<IScadApiPlane\>, ComWrapper<IScadApiSectionParameters\>\)

AddSection through the native SCAD API.

```csharp
public static ComWrapper<IScadApiObject> AddSection(this ComWrapper<IScadApiPlane> source, ComWrapper<IScadApiSectionParameters> parameters)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddSectionLabel_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__"></a> AddSectionLabel\(ComWrapper<IScadApiPlane\>, ComWrapper<IScadApiSectionLabelParameters\>\)

AddSectionLabel through the native SCAD API.

```csharp
public static ComWrapper<IScadApiObject> AddSectionLabel(this ComWrapper<IScadApiPlane> source, ComWrapper<IScadApiSectionLabelParameters> parameters)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddSpiral_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Int32_System_Boolean_System_Double_"></a> AddSpiral\(ComWrapper<IScadApiPlane\>, double, double, double, double, double, double, int, bool, double\)

Create a native Archimedean spiral in plane-local XY.

```csharp
public static ComWrapper<IScadApiObject> AddSpiral(this ComWrapper<IScadApiPlane> source, double centerX, double centerY, double startX, double startY, double endX, double endY, int loops, bool counterClockwise, double deviation)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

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

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddSpline_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSplineGeometry__System_Boolean_System_Double_System_Double_System_Double_"></a> AddSpline\(ComWrapper<IScadApiPlane\>, ComWrapper<IScadApiSplineGeometry\>, bool, double, double, double\)

```csharp
public static ComWrapper<IScadApiObject> AddSpline(this ComWrapper<IScadApiPlane> source, ComWrapper<IScadApiSplineGeometry> geometry, bool closed, double approximationTolerance, double inAngle, double outAngle)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`geometry` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSplineGeometry](SCADAPI.Model.IScadApiSplineGeometry.md)\>

`closed` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`approximationTolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`inAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`outAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddTable_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__"></a> AddTable\(ComWrapper<IScadApiPlane\>, ComWrapper<IScadApiTableParameters\>\)

AddTable through the native SCAD API.

```csharp
public static ComWrapper<IScadApiObject> AddTable(this ComWrapper<IScadApiPlane> source, ComWrapper<IScadApiTableParameters> parameters)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddText_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTextParameters__"></a> AddText\(ComWrapper<IScadApiPlane\>, ComWrapper<IScadApiTextParameters\>\)

AddText through the native typed interface.

```csharp
public static ComWrapper<IScadApiObject> AddText(this ComWrapper<IScadApiPlane> source, ComWrapper<IScadApiTextParameters> parameters)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_AddToleranceFrame_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__"></a> AddToleranceFrame\(ComWrapper<IScadApiPlane\>, ComWrapper<IScadApiToleranceFrameParameters\>\)

AddToleranceFrame using the native typed interface.

```csharp
public static ComWrapper<IScadApiObject> AddToleranceFrame(this ComWrapper<IScadApiPlane> source, ComWrapper<IScadApiToleranceFrameParameters> parameters)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_CopyObject_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Int64_System_String_"></a> CopyObject\(ComWrapper<IScadApiPlane\>, long, string\)

Copy a supported independent owner in this plane with new owner and part IDs.

```csharp
public static ComWrapper<IScadApiObject> CopyObject(this ComWrapper<IScadApiPlane> source, long id, string name)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_CreateBlockBuilder_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__"></a> CreateBlockBuilder\(ComWrapper<IScadApiPlane\>\)

CreateBlockBuilder through the native SCAD contract.

```csharp
public static ComWrapper<IScadApiBlockBuilder> CreateBlockBuilder(this ComWrapper<IScadApiPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockBuilder](SCADAPI.Model.IScadApiBlockBuilder.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_CreateDatumParameters_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__"></a> CreateDatumParameters\(ComWrapper<IScadApiPlane\>\)

Create reusable detached Datum parameters; populate required fields before AddDatum.

```csharp
public static ComWrapper<IScadApiDatumParameters> CreateDatumParameters(this ComWrapper<IScadApiPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_CreateLeaderParameters_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__"></a> CreateLeaderParameters\(ComWrapper<IScadApiPlane\>\)

Create reusable detached Leader parameters; populate required fields before AddLeader.

```csharp
public static ComWrapper<IScadApiLeaderParameters> CreateLeaderParameters(this ComWrapper<IScadApiPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_CreateProfileGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__"></a> CreateProfileGeometry\(ComWrapper<IScadApiPlane\>\)

```csharp
public static ComWrapper<IScadApiProfileGeometry> CreateProfileGeometry(this ComWrapper<IScadApiPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfileGeometry](SCADAPI.Model.IScadApiProfileGeometry.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_CreateRoughnessParameters_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__"></a> CreateRoughnessParameters\(ComWrapper<IScadApiPlane\>\)

Create reusable detached Roughness parameters; populate required fields before AddRoughness.

```csharp
public static ComWrapper<IScadApiRoughnessParameters> CreateRoughnessParameters(this ComWrapper<IScadApiPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_CreateSectionLabelParameters_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__"></a> CreateSectionLabelParameters\(ComWrapper<IScadApiPlane\>\)

CreateSectionLabelParameters through the native SCAD API.

```csharp
public static ComWrapper<IScadApiSectionLabelParameters> CreateSectionLabelParameters(this ComWrapper<IScadApiPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_CreateSectionParameters_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__"></a> CreateSectionParameters\(ComWrapper<IScadApiPlane\>\)

CreateSectionParameters through the native SCAD API.

```csharp
public static ComWrapper<IScadApiSectionParameters> CreateSectionParameters(this ComWrapper<IScadApiPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_CreateSplineGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__"></a> CreateSplineGeometry\(ComWrapper<IScadApiPlane\>\)

```csharp
public static ComWrapper<IScadApiSplineGeometry> CreateSplineGeometry(this ComWrapper<IScadApiPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSplineGeometry](SCADAPI.Model.IScadApiSplineGeometry.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_CreateTableParameters_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__"></a> CreateTableParameters\(ComWrapper<IScadApiPlane\>\)

CreateTableParameters through the native SCAD API.

```csharp
public static ComWrapper<IScadApiTableParameters> CreateTableParameters(this ComWrapper<IScadApiPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_CreateTextParameters_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__"></a> CreateTextParameters\(ComWrapper<IScadApiPlane\>\)

Create reusable detached Text parameters; populate required fields before AddText.

```csharp
public static ComWrapper<IScadApiTextParameters> CreateTextParameters(this ComWrapper<IScadApiPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_CreateToleranceFrameParameters_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__"></a> CreateToleranceFrameParameters\(ComWrapper<IScadApiPlane\>\)

Create reusable detached ToleranceFrame parameters; populate required fields before AddToleranceFrame.

```csharp
public static ComWrapper<IScadApiToleranceFrameParameters> CreateToleranceFrameParameters(this ComWrapper<IScadApiPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_DeleteLink_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Int64_"></a> DeleteLink\(ComWrapper<IScadApiPlane\>, long\)

The X of the native Links tab: the user link with this ID of this plane alone. An ID the plane has not
            (a link already gone, of another plane or drawing) is an error and throws; TryDeleteLink returns it as the
            status.

```csharp
public static void DeleteLink(this ComWrapper<IScadApiPlane> source, long linkId)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`linkId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_DeleteObject_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Int64_"></a> DeleteObject\(ComWrapper<IScadApiPlane\>, long\)

Delete an independent object in this plane through native history.

```csharp
public static void DeleteObject(this ComWrapper<IScadApiPlane> source, long id)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_FindLink_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Int64_"></a> FindLink\(ComWrapper<IScadApiPlane\>, long\)

The user link with this drawing-local ID; an IsNull wrapper with success if the plane has none.

```csharp
public static ComWrapper<IScadApiLink> FindLink(this ComWrapper<IScadApiPlane> source, long linkId)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`linkId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_FindLinkBetween_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int32_System_Int64_System_Int32_"></a> FindLinkBetween\(ComWrapper<IScadApiPlane\>, TScadApiLinkKind, long, int, long, int\)

The user link of this kind between these participants; an IsNull wrapper with success if there is
            none. A lock has secondId -1.

```csharp
public static ComWrapper<IScadApiLink> FindLinkBetween(this ComWrapper<IScadApiPlane> source, TScadApiLinkKind kind, long firstId, int firstPoint, long secondId, int secondPoint)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`firstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`firstPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`secondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`secondPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_FindObject_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Int64_"></a> FindObject\(ComWrapper<IScadApiPlane\>, long\)

Returns an IsNull wrapper with success when the ID is absent from this plane.

```csharp
public static ComWrapper<IScadApiObject> FindObject(this ComWrapper<IScadApiPlane> source, long id)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__"></a> GetInfo\(ComWrapper<IScadApiPlane\>\)

```csharp
public static TScadApiPlaneInfo GetInfo(this ComWrapper<IScadApiPlane> plane)
```

#### Parameters

`plane` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

#### Returns

 [TScadApiPlaneInfo](SCADAPI.Model.TScadApiPlaneInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_GetLink_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Int64_System_Int32_"></a> GetLink\(ComWrapper<IScadApiPlane\>, long, int\)

A user link of the object by zero-based index; objectId -1 for the links of the plane.

```csharp
public static ComWrapper<IScadApiLink> GetLink(this ComWrapper<IScadApiPlane> source, long objectId, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`objectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_GetLinkCount_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Int64_"></a> GetLinkCount\(ComWrapper<IScadApiPlane\>, long\)

The number of user links of the object; objectId -1 counts every user link of the plane.

```csharp
public static int GetLinkCount(this ComWrapper<IScadApiPlane> source, long objectId)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`objectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_GetMatrix_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__"></a> GetMatrix\(ComWrapper<IScadApiPlane\>\)

Read Matrix through its COM property.

```csharp
public static TST3DMatrix GetMatrix(this ComWrapper<IScadApiPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_GetName_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__"></a> GetName\(ComWrapper<IScadApiPlane\>\)

Read Name through its COM property.

```csharp
public static string GetName(this ComWrapper<IScadApiPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_GetObject_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Int32_"></a> GetObject\(ComWrapper<IScadApiPlane\>, int\)

```csharp
public static ComWrapper<IScadApiObject> GetObject(this ComWrapper<IScadApiPlane> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_GetObjectCount_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__"></a> GetObjectCount\(ComWrapper<IScadApiPlane\>\)

Full live list; do not add/delete objects while iterating by index.

```csharp
public static int GetObjectCount(this ComWrapper<IScadApiPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_GetSnapEnabled_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__"></a> GetSnapEnabled\(ComWrapper<IScadApiPlane\>\)

Read SnapEnabled through its COM property.

```csharp
public static bool GetSnapEnabled(this ComWrapper<IScadApiPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_GetVisible_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__"></a> GetVisible\(ComWrapper<IScadApiPlane\>\)

Read Visible through its COM property.

```csharp
public static bool GetVisible(this ComWrapper<IScadApiPlane> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_SetMatrix_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__STTypes_TST3DMatrix_"></a> SetMatrix\(ComWrapper<IScadApiPlane\>, TST3DMatrix\)

Set Matrix through its COM property; failures raise a COM exception.

```csharp
public static void SetMatrix(this ComWrapper<IScadApiPlane> source, TST3DMatrix value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`value` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_SetName_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_String_"></a> SetName\(ComWrapper<IScadApiPlane\>, string\)

Set Name through its COM property; failures raise a COM exception.

```csharp
public static void SetName(this ComWrapper<IScadApiPlane> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_SetSnapEnabled_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Boolean_"></a> SetSnapEnabled\(ComWrapper<IScadApiPlane\>, bool\)

Set SnapEnabled through its COM property; failures raise a COM exception.

```csharp
public static void SetSnapEnabled(this ComWrapper<IScadApiPlane> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_SetVisible_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Boolean_"></a> SetVisible\(ComWrapper<IScadApiPlane\>, bool\)

Set Visible through its COM property; failures raise a COM exception.

```csharp
public static void SetVisible(this ComWrapper<IScadApiPlane> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddAngularDimension_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__SCADAPI_Model_TScadApiAngularDimensionGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddAngularDimension\(ComWrapper<IScadApiPlane\>, TScadApiAngularDimensionGeometry, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiObject> TryAddAngularDimension(this ComWrapper<IScadApiPlane> source, TScadApiAngularDimensionGeometry geometry, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`geometry` [TScadApiAngularDimensionGeometry](SCADAPI.Model.TScadApiAngularDimensionGeometry.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddArc_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Double_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddArc\(ComWrapper<IScadApiPlane\>, double, double, double, double, double, out TResultStatus\)

Create one undoable arc in plane-local XY, in model units. Angles are radians; 0 &lt; abs(sweepAngle) &lt; 2*pi, positive counterclockwise. Return the status without throwing for API errors.

```csharp
public static ComWrapper<IScadApiObject> TryAddArc(this ComWrapper<IScadApiPlane> source, double centerX, double centerY, double radius, double startAngle, double sweepAngle, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`sweepAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddBlock_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockBuilder__System_String_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddBlock\(ComWrapper<IScadApiPlane\>, ComWrapper<IScadApiBlockBuilder\>, string, double, double, out TResultStatus\)

Create from a bound buffer and return the native status. Success clears the buffer.

```csharp
public static ComWrapper<IScadApiObject> TryAddBlock(this ComWrapper<IScadApiPlane> source, ComWrapper<IScadApiBlockBuilder> builder, string name, double baseX, double baseY, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`builder` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockBuilder](SCADAPI.Model.IScadApiBlockBuilder.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`baseX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`baseY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddChamfer_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Int64_System_Int64_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddChamfer\(ComWrapper<IScadApiPlane\>, long, long, double, double, double, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiObject> TryAddChamfer(this ComWrapper<IScadApiPlane> source, long firstId, long secondId, double x, double y, double size, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`firstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`secondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`size` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddCircle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddCircle\(ComWrapper<IScadApiPlane\>, double, double, double, out TResultStatus\)

Create one undoable circle in plane-local XY, in model units. Return the status without throwing for API errors.

```csharp
public static ComWrapper<IScadApiObject> TryAddCircle(this ComWrapper<IScadApiPlane> source, double centerX, double centerY, double radius, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddConstraint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddConstraint\(ComWrapper<IScadApiPlane\>, TScadApiLinkKind, long, long, out TResultStatus\)

AddConstraint and return the native status.

```csharp
public static ComWrapper<IScadApiLink> TryAddConstraint(this ComWrapper<IScadApiPlane> source, TScadApiLinkKind kind, long firstId, long secondId, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`firstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`secondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddCreationLink_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int32_System_Int64_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddCreationLink\(ComWrapper<IScadApiPlane\>, TScadApiLinkKind, long, int, long, int, out TResultStatus\)

AddCreationLink and return the native status.

```csharp
public static ComWrapper<IScadApiLink> TryAddCreationLink(this ComWrapper<IScadApiPlane> source, TScadApiLinkKind kind, long firstId, int firstPoint, long secondId, int secondPoint, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`firstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`firstPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`secondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`secondPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddDatum_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryAddDatum\(ComWrapper<IScadApiPlane\>, ComWrapper<IScadApiDatumParameters\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiObject> TryAddDatum(this ComWrapper<IScadApiPlane> source, ComWrapper<IScadApiDatumParameters> parameters, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddFillet_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Int64_System_Int64_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddFillet\(ComWrapper<IScadApiPlane\>, long, long, double, double, double, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiObject> TryAddFillet(this ComWrapper<IScadApiPlane> source, long firstId, long secondId, double x, double y, double size, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`firstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`secondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`size` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddFunctionProfile_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_String_System_String_System_Double_System_Double_System_Int32_System_Boolean_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddFunctionProfile\(ComWrapper<IScadApiPlane\>, string, string, double, double, int, bool, double, double, double, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiObject> TryAddFunctionProfile(this ComWrapper<IScadApiPlane> source, string expressionX, string expressionY, double argumentMinimum, double argumentMaximum, int steps, bool polar, double insertX, double insertY, double rotation, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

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

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddHatch_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__SCADAPI_Model_TScadApiHatchGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddHatch\(ComWrapper<IScadApiPlane\>, TScadApiHatchGeometry, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiObject> TryAddHatch(this ComWrapper<IScadApiPlane> source, TScadApiHatchGeometry geometry, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`geometry` [TScadApiHatchGeometry](SCADAPI.Model.TScadApiHatchGeometry.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddLeader_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryAddLeader\(ComWrapper<IScadApiPlane\>, ComWrapper<IScadApiLeaderParameters\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiObject> TryAddLeader(this ComWrapper<IScadApiPlane> source, ComWrapper<IScadApiLeaderParameters> parameters, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddLine_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddLine\(ComWrapper<IScadApiPlane\>, double, double, double, double, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiObject> TryAddLine(this ComWrapper<IScadApiPlane> plane, double x1, double y1, double x2, double y2, out TResultStatus status)
```

#### Parameters

`plane` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddLinearDimension_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__SCADAPI_Model_TScadApiLinearDimensionGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddLinearDimension\(ComWrapper<IScadApiPlane\>, TScadApiLinearDimensionGeometry, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiObject> TryAddLinearDimension(this ComWrapper<IScadApiPlane> source, TScadApiLinearDimensionGeometry geometry, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`geometry` [TScadApiLinearDimensionGeometry](SCADAPI.Model.TScadApiLinearDimensionGeometry.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddLock_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddLock\(ComWrapper<IScadApiPlane\>, TScadApiLinkKind, long, int, out TResultStatus\)

AddLock and return the native status.

```csharp
public static ComWrapper<IScadApiLink> TryAddLock(this ComWrapper<IScadApiPlane> source, TScadApiLinkKind kind, long objectId, int point, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`objectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`point` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddPoint\(ComWrapper<IScadApiPlane\>, double, double, out TResultStatus\)

Create one undoable point in plane-local XY, in model units. Return the status without throwing for API errors.

```csharp
public static ComWrapper<IScadApiObject> TryAddPoint(this ComWrapper<IScadApiPlane> source, double x, double y, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddProfile_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiProfileGeometry__CAMAPI_ResultStatus_TResultStatus__"></a> TryAddProfile\(ComWrapper<IScadApiPlane\>, ComWrapper<IScadApiProfileGeometry\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiObject> TryAddProfile(this ComWrapper<IScadApiPlane> source, ComWrapper<IScadApiProfileGeometry> geometry, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`geometry` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfileGeometry](SCADAPI.Model.IScadApiProfileGeometry.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddRadialDimension_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__SCADAPI_Model_TScadApiRadialDimensionGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddRadialDimension\(ComWrapper<IScadApiPlane\>, TScadApiRadialDimensionGeometry, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiObject> TryAddRadialDimension(this ComWrapper<IScadApiPlane> source, TScadApiRadialDimensionGeometry geometry, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`geometry` [TScadApiRadialDimensionGeometry](SCADAPI.Model.TScadApiRadialDimensionGeometry.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddRectangle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Double_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddRectangle\(ComWrapper<IScadApiPlane\>, double, double, double, double, double, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiObject> TryAddRectangle(this ComWrapper<IScadApiPlane> source, double x, double y, double width, double height, double angle, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`height` [double](https://learn.microsoft.com/dotnet/api/system.double)

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddRoughness_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryAddRoughness\(ComWrapper<IScadApiPlane\>, ComWrapper<IScadApiRoughnessParameters\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiObject> TryAddRoughness(this ComWrapper<IScadApiPlane> source, ComWrapper<IScadApiRoughnessParameters> parameters, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddSection_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryAddSection\(ComWrapper<IScadApiPlane\>, ComWrapper<IScadApiSectionParameters\>, out TResultStatus\)

Return the AddSection result and its native status.

```csharp
public static ComWrapper<IScadApiObject> TryAddSection(this ComWrapper<IScadApiPlane> source, ComWrapper<IScadApiSectionParameters> parameters, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddSectionLabel_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryAddSectionLabel\(ComWrapper<IScadApiPlane\>, ComWrapper<IScadApiSectionLabelParameters\>, out TResultStatus\)

Return the AddSectionLabel result and its native status.

```csharp
public static ComWrapper<IScadApiObject> TryAddSectionLabel(this ComWrapper<IScadApiPlane> source, ComWrapper<IScadApiSectionLabelParameters> parameters, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddSpiral_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Int32_System_Boolean_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddSpiral\(ComWrapper<IScadApiPlane\>, double, double, double, double, double, double, int, bool, double, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiObject> TryAddSpiral(this ComWrapper<IScadApiPlane> source, double centerX, double centerY, double startX, double startY, double endX, double endY, int loops, bool counterClockwise, double deviation, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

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

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddSpline_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSplineGeometry__System_Boolean_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddSpline\(ComWrapper<IScadApiPlane\>, ComWrapper<IScadApiSplineGeometry\>, bool, double, double, double, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiObject> TryAddSpline(this ComWrapper<IScadApiPlane> source, ComWrapper<IScadApiSplineGeometry> geometry, bool closed, double approximationTolerance, double inAngle, double outAngle, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`geometry` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSplineGeometry](SCADAPI.Model.IScadApiSplineGeometry.md)\>

`closed` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`approximationTolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`inAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`outAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddTable_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryAddTable\(ComWrapper<IScadApiPlane\>, ComWrapper<IScadApiTableParameters\>, out TResultStatus\)

Return the AddTable result and its native status.

```csharp
public static ComWrapper<IScadApiObject> TryAddTable(this ComWrapper<IScadApiPlane> source, ComWrapper<IScadApiTableParameters> parameters, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddText_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTextParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryAddText\(ComWrapper<IScadApiPlane\>, ComWrapper<IScadApiTextParameters\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiObject> TryAddText(this ComWrapper<IScadApiPlane> source, ComWrapper<IScadApiTextParameters> parameters, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryAddToleranceFrame_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryAddToleranceFrame\(ComWrapper<IScadApiPlane\>, ComWrapper<IScadApiToleranceFrameParameters\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiObject> TryAddToleranceFrame(this ComWrapper<IScadApiPlane> source, ComWrapper<IScadApiToleranceFrameParameters> parameters, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`parameters` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryCopyObject_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Int64_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TryCopyObject\(ComWrapper<IScadApiPlane\>, long, string, out TResultStatus\)

Copy a supported independent owner in this plane with new owner and part IDs. Return the native status.

```csharp
public static ComWrapper<IScadApiObject> TryCopyObject(this ComWrapper<IScadApiPlane> source, long id, string name, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryCreateBlockBuilder_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateBlockBuilder\(ComWrapper<IScadApiPlane\>, out TResultStatus\)

CreateBlockBuilder and return the native status.

```csharp
public static ComWrapper<IScadApiBlockBuilder> TryCreateBlockBuilder(this ComWrapper<IScadApiPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockBuilder](SCADAPI.Model.IScadApiBlockBuilder.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryCreateDatumParameters_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateDatumParameters\(ComWrapper<IScadApiPlane\>, out TResultStatus\)

Create a parameter buffer and return its status without throwing on a reported error.

```csharp
public static ComWrapper<IScadApiDatumParameters> TryCreateDatumParameters(this ComWrapper<IScadApiPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryCreateLeaderParameters_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateLeaderParameters\(ComWrapper<IScadApiPlane\>, out TResultStatus\)

Create a parameter buffer and return its status without throwing on a reported error.

```csharp
public static ComWrapper<IScadApiLeaderParameters> TryCreateLeaderParameters(this ComWrapper<IScadApiPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryCreateProfileGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateProfileGeometry\(ComWrapper<IScadApiPlane\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiProfileGeometry> TryCreateProfileGeometry(this ComWrapper<IScadApiPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfileGeometry](SCADAPI.Model.IScadApiProfileGeometry.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryCreateRoughnessParameters_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateRoughnessParameters\(ComWrapper<IScadApiPlane\>, out TResultStatus\)

Create a parameter buffer and return its status without throwing on a reported error.

```csharp
public static ComWrapper<IScadApiRoughnessParameters> TryCreateRoughnessParameters(this ComWrapper<IScadApiPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryCreateSectionLabelParameters_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateSectionLabelParameters\(ComWrapper<IScadApiPlane\>, out TResultStatus\)

Return the CreateSectionLabelParameters result and its native status.

```csharp
public static ComWrapper<IScadApiSectionLabelParameters> TryCreateSectionLabelParameters(this ComWrapper<IScadApiPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryCreateSectionParameters_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateSectionParameters\(ComWrapper<IScadApiPlane\>, out TResultStatus\)

Return the CreateSectionParameters result and its native status.

```csharp
public static ComWrapper<IScadApiSectionParameters> TryCreateSectionParameters(this ComWrapper<IScadApiPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryCreateSplineGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateSplineGeometry\(ComWrapper<IScadApiPlane\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiSplineGeometry> TryCreateSplineGeometry(this ComWrapper<IScadApiPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSplineGeometry](SCADAPI.Model.IScadApiSplineGeometry.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryCreateTableParameters_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateTableParameters\(ComWrapper<IScadApiPlane\>, out TResultStatus\)

Return the CreateTableParameters result and its native status.

```csharp
public static ComWrapper<IScadApiTableParameters> TryCreateTableParameters(this ComWrapper<IScadApiPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryCreateTextParameters_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateTextParameters\(ComWrapper<IScadApiPlane\>, out TResultStatus\)

Create a parameter buffer and return its status without throwing on a reported error.

```csharp
public static ComWrapper<IScadApiTextParameters> TryCreateTextParameters(this ComWrapper<IScadApiPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryCreateToleranceFrameParameters_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateToleranceFrameParameters\(ComWrapper<IScadApiPlane\>, out TResultStatus\)

Create a parameter buffer and return its status without throwing on a reported error.

```csharp
public static ComWrapper<IScadApiToleranceFrameParameters> TryCreateToleranceFrameParameters(this ComWrapper<IScadApiPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryDeleteLink_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryDeleteLink\(ComWrapper<IScadApiPlane\>, long, out TResultStatus\)

DeleteLink and return the native status.

```csharp
public static void TryDeleteLink(this ComWrapper<IScadApiPlane> source, long linkId, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`linkId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryDeleteObject_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryDeleteObject\(ComWrapper<IScadApiPlane\>, long, out TResultStatus\)

Delete an independent object in this plane through native history. Return the native status.

```csharp
public static void TryDeleteObject(this ComWrapper<IScadApiPlane> source, long id, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryFindLink_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryFindLink\(ComWrapper<IScadApiPlane\>, long, out TResultStatus\)

FindLink and return the native status.

```csharp
public static ComWrapper<IScadApiLink> TryFindLink(this ComWrapper<IScadApiPlane> source, long linkId, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`linkId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryFindLinkBetween_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int32_System_Int64_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryFindLinkBetween\(ComWrapper<IScadApiPlane\>, TScadApiLinkKind, long, int, long, int, out TResultStatus\)

FindLinkBetween and return the native status.

```csharp
public static ComWrapper<IScadApiLink> TryFindLinkBetween(this ComWrapper<IScadApiPlane> source, TScadApiLinkKind kind, long firstId, int firstPoint, long secondId, int secondPoint, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`firstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`firstPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`secondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`secondPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryFindObject_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryFindObject\(ComWrapper<IScadApiPlane\>, long, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiObject> TryFindObject(this ComWrapper<IScadApiPlane> source, long id, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadApiPlane\>, out TResultStatus\)

```csharp
public static TScadApiPlaneInfo TryGetInfo(this ComWrapper<IScadApiPlane> plane, out TResultStatus status)
```

#### Parameters

`plane` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiPlaneInfo](SCADAPI.Model.TScadApiPlaneInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryGetLink_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Int64_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetLink\(ComWrapper<IScadApiPlane\>, long, int, out TResultStatus\)

GetLink and return the native status.

```csharp
public static ComWrapper<IScadApiLink> TryGetLink(this ComWrapper<IScadApiPlane> source, long objectId, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`objectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryGetLinkCount_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetLinkCount\(ComWrapper<IScadApiPlane\>, long, out TResultStatus\)

GetLinkCount and return the native status.

```csharp
public static int TryGetLinkCount(this ComWrapper<IScadApiPlane> source, long objectId, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`objectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryGetObject_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetObject\(ComWrapper<IScadApiPlane\>, int, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiObject> TryGetObject(this ComWrapper<IScadApiPlane> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadPlaneHelper_TryGetObjectCount_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiPlane__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetObjectCount\(ComWrapper<IScadApiPlane\>, out TResultStatus\)

```csharp
public static int TryGetObjectCount(this ComWrapper<IScadApiPlane> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

