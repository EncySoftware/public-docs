# <a id="CADAPI_DotnetHelper_ModelHelper"></a> Class ModelHelper

Namespace: [CADAPI.DotnetHelper](CADAPI.DotnetHelper.md)  
Assembly: CADAPI.DotnetHelper.dll  

Helper extensions for [ICadApiModel](CADAPI.Model.ICadApiModel.md).

```csharp
public static class ModelHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelHelper](CADAPI.DotnetHelper.ModelHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CADAPI_DotnetHelper_ModelHelper_AddChamfer_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiModel__System_Collections_Generic_IEnumerable_System_String__System_Double_"></a> AddChamfer\(ComWrapper<ICadApiModel\>, IEnumerable<string\>, double\)

Append a chamfer on the topology edges identified by <code class="paramref">edgeIds</code>.
Obtain IDs through <code>Body.EdgeId(index)</code>.

```csharp
public static ComWrapper<ICadApiChamferFeature> AddChamfer(this ComWrapper<ICadApiModel> modelCom, IEnumerable<string> edgeIds, double size)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiModel](CADAPI.Model.ICadApiModel.md)\>

`edgeIds` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

`size` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiChamferFeature](CADAPI.Feature.ICadApiChamferFeature.md)\>

### <a id="CADAPI_DotnetHelper_ModelHelper_AddDraft_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiModel__System_Collections_Generic_IEnumerable_System_String__System_Double_"></a> AddDraft\(ComWrapper<ICadApiModel\>, IEnumerable<string\>, double\)

Append a draft on the topology faces identified by <code class="paramref">faceIds</code>.
Obtain IDs through <code>Body.FaceId(index)</code>.

```csharp
public static ComWrapper<ICadApiDraftFeature> AddDraft(this ComWrapper<ICadApiModel> modelCom, IEnumerable<string> faceIds, double angle)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiModel](CADAPI.Model.ICadApiModel.md)\>

`faceIds` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiDraftFeature](CADAPI.Feature.ICadApiDraftFeature.md)\>

### <a id="CADAPI_DotnetHelper_ModelHelper_AddExtrude_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiModel__CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketchFace__System_Double_"></a> AddExtrude\(ComWrapper<ICadApiModel\>, ComWrapper<ICadApiSketchFace\>, double\)

Append an extrude feature on the given sketch face with signed
depth. Body geometry materialises on the next <code>Save</code>.

```csharp
public static ComWrapper<ICadApiExtrudeFeature> AddExtrude(this ComWrapper<ICadApiModel> modelCom, ComWrapper<ICadApiSketchFace> faceCom, double depth)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiModel](CADAPI.Model.ICadApiModel.md)\>

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketchFace](CADAPI.Model.ICadApiSketchFace.md)\>

`depth` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiExtrudeFeature](CADAPI.Feature.ICadApiExtrudeFeature.md)\>

### <a id="CADAPI_DotnetHelper_ModelHelper_AddFillet_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiModel__System_Collections_Generic_IEnumerable_System_String__System_Double_"></a> AddFillet\(ComWrapper<ICadApiModel\>, IEnumerable<string\>, double\)

Append a fillet on the topology edges identified by <code class="paramref">edgeIds</code>.
Obtain IDs through <code>Body.EdgeId(index)</code>.

```csharp
public static ComWrapper<ICadApiFilletFeature> AddFillet(this ComWrapper<ICadApiModel> modelCom, IEnumerable<string> edgeIds, double radius)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiModel](CADAPI.Model.ICadApiModel.md)\>

`edgeIds` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFilletFeature](CADAPI.Feature.ICadApiFilletFeature.md)\>

### <a id="CADAPI_DotnetHelper_ModelHelper_AddRevolve_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiModel__CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSketchFace__System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_"></a> AddRevolve\(ComWrapper<ICadApiModel\>, ComWrapper<ICadApiSketchFace\>, double, double, double, double, double, double, double\)

Append a revolve feature: rotate the given sketch face around the
axis that passes through (axisX, axisY, axisZ) with direction
(dirX, dirY, dirZ) by <code class="paramref">angle</code> degrees. The direction
must not be a zero vector. Body geometry materialises on the next <code>Save</code>.

```csharp
public static ComWrapper<ICadApiRevolveFeature> AddRevolve(this ComWrapper<ICadApiModel> modelCom, ComWrapper<ICadApiSketchFace> faceCom, double axisX, double axisY, double axisZ, double dirX, double dirY, double dirZ, double angle)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiModel](CADAPI.Model.ICadApiModel.md)\>

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketchFace](CADAPI.Model.ICadApiSketchFace.md)\>

`axisX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`axisY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`axisZ` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dirX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dirY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dirZ` [double](https://learn.microsoft.com/dotnet/api/system.double)

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiRevolveFeature](CADAPI.Feature.ICadApiRevolveFeature.md)\>

### <a id="CADAPI_DotnetHelper_ModelHelper_AddSketch_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiModel__System_Int32_System_Double_"></a> AddSketch\(ComWrapper<ICadApiModel\>, int, double\)

Add a 2D sketch on one of the orthogonal coordinate planes.
<code class="paramref">normalAxis</code>: 1 = X axis (YZ plane), 2 = Y axis
(XZ plane), 3 = Z axis (XY plane). <code class="paramref">offset</code>
shifts the plane along the chosen axis. Draw with
<code>AddLine</code> / <code>AddRectangle</code> on the returned sketch,
then call [Save(ComWrapper\<ICadApiModel\>)](CADAPI.DotnetHelper.ModelHelper.md#CADAPI_DotnetHelper_ModelHelper_Save_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiModel__) on this model to publish it as a
child tree node of the host CAD group.

```csharp
public static ComWrapper<ICadApiSketch> AddSketch(this ComWrapper<ICadApiModel> modelCom, int normalAxis, double offset)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiModel](CADAPI.Model.ICadApiModel.md)\>

`normalAxis` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`offset` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

### <a id="CADAPI_DotnetHelper_ModelHelper_AddSketchOnFace_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiModel__CAMAPI_DotnetHelper_ComWrapper_CADAPI_Body_ICadApiFace__"></a> AddSketchOnFace\(ComWrapper<ICadApiModel\>, ComWrapper<ICadApiFace\>\)

Add a sketch directly on a planar topology face. The face must come
from a CAD feature; non-planar faces are rejected by CADAPI.

```csharp
public static ComWrapper<ICadApiSketch> AddSketchOnFace(this ComWrapper<ICadApiModel> modelCom, ComWrapper<ICadApiFace> faceCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiModel](CADAPI.Model.ICadApiModel.md)\>

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFace](CADAPI.Body.ICadApiFace.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

### <a id="CADAPI_DotnetHelper_ModelHelper_Bodies_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiModel__"></a> Bodies\(ComWrapper<ICadApiModel\>\)

Enumerate all bodies.

```csharp
public static IEnumerable<ComWrapper<ICadApiBody>> Bodies(this ComWrapper<ICadApiModel> modelCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiModel](CADAPI.Model.ICadApiModel.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiBody](CADAPI.Body.ICadApiBody.md)\>\>

### <a id="CADAPI_DotnetHelper_ModelHelper_Body_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiModel__System_Int32_"></a> Body\(ComWrapper<ICadApiModel\>, int\)

Return the body at the given zero-based index.

```csharp
public static ComWrapper<ICadApiBody> Body(this ComWrapper<ICadApiModel> modelCom, int index)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiModel](CADAPI.Model.ICadApiModel.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiBody](CADAPI.Body.ICadApiBody.md)\>

### <a id="CADAPI_DotnetHelper_ModelHelper_BodyCount_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiModel__"></a> BodyCount\(ComWrapper<ICadApiModel\>\)

Number of bodies (parts) in this CAD model. A body is produced
by an import / extrude / revolve / sweep / merge feature.

```csharp
public static int BodyCount(this ComWrapper<ICadApiModel> modelCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiModel](CADAPI.Model.ICadApiModel.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADAPI_DotnetHelper_ModelHelper_Face_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiModel__System_String_"></a> Face\(ComWrapper<ICadApiModel\>, string\)

Topology face by the ID returned by <code>Body.FaceId</code>. The face is a
handle resolved on every use; edge and unknown IDs raise an error.

```csharp
public static ComWrapper<ICadApiFace> Face(this ComWrapper<ICadApiModel> modelCom, string faceId)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiModel](CADAPI.Model.ICadApiModel.md)\>

`faceId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFace](CADAPI.Body.ICadApiFace.md)\>

### <a id="CADAPI_DotnetHelper_ModelHelper_Feature_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiModel__System_Int32_"></a> Feature\(ComWrapper<ICadApiModel\>, int\)

Return the feature at the given zero-based index.

```csharp
public static ComWrapper<ICadApiFeature> Feature(this ComWrapper<ICadApiModel> modelCom, int index)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiModel](CADAPI.Model.ICadApiModel.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFeature](CADAPI.Feature.ICadApiFeature.md)\>

### <a id="CADAPI_DotnetHelper_ModelHelper_FeatureCount_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiModel__"></a> FeatureCount\(ComWrapper<ICadApiModel\>\)

Number of features in this CAD model's construction tree.

```csharp
public static int FeatureCount(this ComWrapper<ICadApiModel> modelCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiModel](CADAPI.Model.ICadApiModel.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADAPI_DotnetHelper_ModelHelper_Features_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiModel__"></a> Features\(ComWrapper<ICadApiModel\>\)

Enumerate all features in tree order.

```csharp
public static IEnumerable<ComWrapper<ICadApiFeature>> Features(this ComWrapper<ICadApiModel> modelCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiModel](CADAPI.Model.ICadApiModel.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFeature](CADAPI.Feature.ICadApiFeature.md)\>\>

### <a id="CADAPI_DotnetHelper_ModelHelper_GetCamFaceFullNames_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiModel__System_String_"></a> GetCamFaceFullNames\(ComWrapper<ICadApiModel\>, string\)

Resolve a CAD face ID to current CAM leaf face names after Save().
One CAD face may map to several CAM faces. Resolve again after rebuilding
or moving geometry. Unknown or unpublished faces raise an error.

```csharp
public static string[] GetCamFaceFullNames(this ComWrapper<ICadApiModel> modelCom, string faceId)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiModel](CADAPI.Model.ICadApiModel.md)\>

`faceId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)\[\]

### <a id="CADAPI_DotnetHelper_ModelHelper_Save_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiModel__"></a> Save\(ComWrapper<ICadApiModel\>\)

Publish in-memory CAD changes (new sketches, bodies) as child
tree nodes of the host CAD group, making them visible to other
CAMAPI consumers. Equivalent to "save sketch + exit CAD" in the
GUI.

```csharp
public static void Save(this ComWrapper<ICadApiModel> modelCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiModel](CADAPI.Model.ICadApiModel.md)\>

### <a id="CADAPI_DotnetHelper_ModelHelper_Sketch_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiModel__System_Int32_"></a> Sketch\(ComWrapper<ICadApiModel\>, int\)

Return the sketch at the given zero-based index.

```csharp
public static ComWrapper<ICadApiSketch> Sketch(this ComWrapper<ICadApiModel> modelCom, int index)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiModel](CADAPI.Model.ICadApiModel.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>

### <a id="CADAPI_DotnetHelper_ModelHelper_SketchCount_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiModel__"></a> SketchCount\(ComWrapper<ICadApiModel\>\)

Number of sketches in this CAD model.

```csharp
public static int SketchCount(this ComWrapper<ICadApiModel> modelCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiModel](CADAPI.Model.ICadApiModel.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADAPI_DotnetHelper_ModelHelper_Sketches_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiModel__"></a> Sketches\(ComWrapper<ICadApiModel\>\)

Enumerate all sketches.

```csharp
public static IEnumerable<ComWrapper<ICadApiSketch>> Sketches(this ComWrapper<ICadApiModel> modelCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiModel](CADAPI.Model.ICadApiModel.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSketch](CADAPI.Model.ICadApiSketch.md)\>\>

