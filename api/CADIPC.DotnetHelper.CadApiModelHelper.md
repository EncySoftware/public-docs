# <a id="CADIPC_DotnetHelper_CadApiModelHelper"></a> Class CadApiModelHelper

Namespace: [CADIPC.DotnetHelper](CADIPC.DotnetHelper.md)  
Assembly: CADIPC.DotnetHelper.dll  

Helper extensions for [ICadIpcModel](CADIPC.Model.ICadIpcModel.md).

```csharp
public static class CadApiModelHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CadApiModelHelper](CADIPC.DotnetHelper.CadApiModelHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CADIPC_DotnetHelper_CadApiModelHelper_AddChamfer_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcModel__CAMAPI_Generic_List_IListString_System_Double_"></a> AddChamfer\(ComWrapper<ICadIpcModel\>, IListString, double\)

Append a chamfer on the given topology edge ids (obtained from
[EdgeId(ComWrapper\<ICadIpcBody\>, int)](CADIPC.DotnetHelper.CadApiBodyHelper.md#CADIPC_DotnetHelper_CadApiBodyHelper_EdgeId_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Body_ICadIpcBody__System_Int32_)). Body geometry materialises on
the next <code>Save</code>.

```csharp
public static ComWrapper<ICadIpcChamferFeature> AddChamfer(this ComWrapper<ICadIpcModel> modelCom, IListString edgeIds, double size)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcModel](CADIPC.Model.ICadIpcModel.md)\>

`edgeIds` [IListString](CAMAPI.Generic.List.IListString.md)

`size` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcChamferFeature](CADIPC.Feature.ICadIpcChamferFeature.md)\>

### <a id="CADIPC_DotnetHelper_CadApiModelHelper_AddDraft_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcModel__CAMAPI_Generic_List_IListString_System_Double_"></a> AddDraft\(ComWrapper<ICadIpcModel\>, IListString, double\)

Append a draft on the given topology face ids (obtained from
[FaceId(ComWrapper\<ICadIpcBody\>, int)](CADIPC.DotnetHelper.CadApiBodyHelper.md#CADIPC_DotnetHelper_CadApiBodyHelper_FaceId_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Body_ICadIpcBody__System_Int32_)). Body geometry materialises on
the next <code>Save</code>.

```csharp
public static ComWrapper<ICadIpcDraftFeature> AddDraft(this ComWrapper<ICadIpcModel> modelCom, IListString faceIds, double angle)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcModel](CADIPC.Model.ICadIpcModel.md)\>

`faceIds` [IListString](CAMAPI.Generic.List.IListString.md)

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcDraftFeature](CADIPC.Feature.ICadIpcDraftFeature.md)\>

### <a id="CADIPC_DotnetHelper_CadApiModelHelper_AddExtrude_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcModel__CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketchFace__System_Double_"></a> AddExtrude\(ComWrapper<ICadIpcModel\>, ComWrapper<ICadIpcSketchFace\>, double\)

Append an extrude feature on the given sketch face with signed
depth. Body geometry materialises on the next <code>Save</code>.

```csharp
public static ComWrapper<ICadIpcExtrudeFeature> AddExtrude(this ComWrapper<ICadIpcModel> modelCom, ComWrapper<ICadIpcSketchFace> faceCom, double depth)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcModel](CADIPC.Model.ICadIpcModel.md)\>

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketchFace](CADIPC.Model.ICadIpcSketchFace.md)\>

`depth` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcExtrudeFeature](CADIPC.Feature.ICadIpcExtrudeFeature.md)\>

### <a id="CADIPC_DotnetHelper_CadApiModelHelper_AddFillet_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcModel__CAMAPI_Generic_List_IListString_System_Double_"></a> AddFillet\(ComWrapper<ICadIpcModel\>, IListString, double\)

Append a fillet on the given topology edge ids (obtained from
[EdgeId(ComWrapper\<ICadIpcBody\>, int)](CADIPC.DotnetHelper.CadApiBodyHelper.md#CADIPC_DotnetHelper_CadApiBodyHelper_EdgeId_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Body_ICadIpcBody__System_Int32_)). Body geometry materialises on
the next <code>Save</code>.

```csharp
public static ComWrapper<ICadIpcFilletFeature> AddFillet(this ComWrapper<ICadIpcModel> modelCom, IListString edgeIds, double radius)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcModel](CADIPC.Model.ICadIpcModel.md)\>

`edgeIds` [IListString](CAMAPI.Generic.List.IListString.md)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFilletFeature](CADIPC.Feature.ICadIpcFilletFeature.md)\>

### <a id="CADIPC_DotnetHelper_CadApiModelHelper_AddRevolve_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcModel__CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSketchFace__System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_"></a> AddRevolve\(ComWrapper<ICadIpcModel\>, ComWrapper<ICadIpcSketchFace\>, double, double, double, double, double, double, double\)

Append a revolve feature: rotate the given sketch face around the
axis that passes through (axisX, axisY, axisZ) with direction
(dirX, dirY, dirZ) by <code class="paramref">angle</code> degrees. The direction
must not be a zero vector. Body geometry materialises on the next <code>Save</code>.

```csharp
public static ComWrapper<ICadIpcRevolveFeature> AddRevolve(this ComWrapper<ICadIpcModel> modelCom, ComWrapper<ICadIpcSketchFace> faceCom, double axisX, double axisY, double axisZ, double dirX, double dirY, double dirZ, double angle)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcModel](CADIPC.Model.ICadIpcModel.md)\>

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketchFace](CADIPC.Model.ICadIpcSketchFace.md)\>

`axisX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`axisY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`axisZ` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dirX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dirY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dirZ` [double](https://learn.microsoft.com/dotnet/api/system.double)

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcRevolveFeature](CADIPC.Feature.ICadIpcRevolveFeature.md)\>

### <a id="CADIPC_DotnetHelper_CadApiModelHelper_AddSketch_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcModel__System_Int32_System_Double_"></a> AddSketch\(ComWrapper<ICadIpcModel\>, int, double\)

Add a 2D sketch on one of the orthogonal coordinate planes via IPC.
<code class="paramref">normalAxis</code>: 1 = YZ plane, 2 = XZ plane, 3 = XY plane.
<code class="paramref">offset</code> shifts the plane along the chosen axis.
Draw with <code>AddLine</code> / <code>AddRectangle</code> on the returned sketch,
then call [Save(ComWrapper\<ICadIpcModel\>)](CADIPC.DotnetHelper.CadApiModelHelper.md#CADIPC_DotnetHelper_CadApiModelHelper_Save_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcModel__) to publish changes as child tree nodes.

```csharp
public static ComWrapper<ICadIpcSketch> AddSketch(this ComWrapper<ICadIpcModel> modelCom, int normalAxis, double offset)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcModel](CADIPC.Model.ICadIpcModel.md)\>

`normalAxis` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`offset` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

### <a id="CADIPC_DotnetHelper_CadApiModelHelper_AddSketchOnFace_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcModel__CAMAPI_DotnetHelper_ComWrapper_CADIPC_Body_ICadIpcFace__"></a> AddSketchOnFace\(ComWrapper<ICadIpcModel\>, ComWrapper<ICadIpcFace\>\)

Add a sketch directly on a planar topology face. The face must come
from a CAD feature; non-planar faces are rejected by CADIPC/CADAPI.

```csharp
public static ComWrapper<ICadIpcSketch> AddSketchOnFace(this ComWrapper<ICadIpcModel> modelCom, ComWrapper<ICadIpcFace> faceCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcModel](CADIPC.Model.ICadIpcModel.md)\>

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFace](CADIPC.Body.ICadIpcFace.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

### <a id="CADIPC_DotnetHelper_CadApiModelHelper_Bodies_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcModel__"></a> Bodies\(ComWrapper<ICadIpcModel\>\)

Enumerate bodies. Dispose each returned wrapper.

```csharp
public static IEnumerable<ComWrapper<ICadIpcBody>> Bodies(this ComWrapper<ICadIpcModel> modelCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcModel](CADIPC.Model.ICadIpcModel.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcBody](CADIPC.Body.ICadIpcBody.md)\>\>

### <a id="CADIPC_DotnetHelper_CadApiModelHelper_Body_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcModel__System_Int32_"></a> Body\(ComWrapper<ICadIpcModel\>, int\)

Return the body at the given zero-based index.

```csharp
public static ComWrapper<ICadIpcBody> Body(this ComWrapper<ICadIpcModel> modelCom, int index)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcModel](CADIPC.Model.ICadIpcModel.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcBody](CADIPC.Body.ICadIpcBody.md)\>

### <a id="CADIPC_DotnetHelper_CadApiModelHelper_BodyCount_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcModel__"></a> BodyCount\(ComWrapper<ICadIpcModel\>\)

Number of bodies (parts) in this CAD model.

```csharp
public static int BodyCount(this ComWrapper<ICadIpcModel> modelCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcModel](CADIPC.Model.ICadIpcModel.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADIPC_DotnetHelper_CadApiModelHelper_Face_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcModel__System_String_"></a> Face\(ComWrapper<ICadIpcModel\>, string\)

Topology face by the ID returned by <code>Body.FaceId</code>. The face is a
handle resolved on every use; edge and unknown IDs raise an error.

```csharp
public static ComWrapper<ICadIpcFace> Face(this ComWrapper<ICadIpcModel> modelCom, string faceId)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcModel](CADIPC.Model.ICadIpcModel.md)\>

`faceId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFace](CADIPC.Body.ICadIpcFace.md)\>

### <a id="CADIPC_DotnetHelper_CadApiModelHelper_Feature_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcModel__System_Int32_"></a> Feature\(ComWrapper<ICadIpcModel\>, int\)

Return the feature at the given zero-based index.

```csharp
public static ComWrapper<ICadIpcFeature> Feature(this ComWrapper<ICadIpcModel> modelCom, int index)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcModel](CADIPC.Model.ICadIpcModel.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md)\>

### <a id="CADIPC_DotnetHelper_CadApiModelHelper_FeatureCount_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcModel__"></a> FeatureCount\(ComWrapper<ICadIpcModel\>\)

Number of features in this CAD model's construction tree.

```csharp
public static int FeatureCount(this ComWrapper<ICadIpcModel> modelCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcModel](CADIPC.Model.ICadIpcModel.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADIPC_DotnetHelper_CadApiModelHelper_Features_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcModel__"></a> Features\(ComWrapper<ICadIpcModel\>\)

Enumerate features. Dispose each returned wrapper.

```csharp
public static IEnumerable<ComWrapper<ICadIpcFeature>> Features(this ComWrapper<ICadIpcModel> modelCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcModel](CADIPC.Model.ICadIpcModel.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md)\>\>

### <a id="CADIPC_DotnetHelper_CadApiModelHelper_GetCamFaceFullNames_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcModel__System_String_"></a> GetCamFaceFullNames\(ComWrapper<ICadIpcModel\>, string\)

Resolve a CAD face ID to current CAM leaf face names after Save().
One CAD face may map to several CAM faces. Resolve again after rebuilding
or moving geometry. Unknown or unpublished faces raise an error.

```csharp
public static string[] GetCamFaceFullNames(this ComWrapper<ICadIpcModel> modelCom, string faceId)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcModel](CADIPC.Model.ICadIpcModel.md)\>

`faceId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)\[\]

### <a id="CADIPC_DotnetHelper_CadApiModelHelper_Save_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcModel__"></a> Save\(ComWrapper<ICadIpcModel\>\)

Publish in-memory CAD changes as child tree nodes of the host CAD group.
Equivalent to "save sketch + exit CAD" in the GUI.

```csharp
public static void Save(this ComWrapper<ICadIpcModel> modelCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcModel](CADIPC.Model.ICadIpcModel.md)\>

### <a id="CADIPC_DotnetHelper_CadApiModelHelper_Sketch_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcModel__System_Int32_"></a> Sketch\(ComWrapper<ICadIpcModel\>, int\)

Return an existing sketch at the given zero-based index.

```csharp
public static ComWrapper<ICadIpcSketch> Sketch(this ComWrapper<ICadIpcModel> modelCom, int index)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcModel](CADIPC.Model.ICadIpcModel.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>

### <a id="CADIPC_DotnetHelper_CadApiModelHelper_SketchCount_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcModel__"></a> SketchCount\(ComWrapper<ICadIpcModel\>\)

Number of sketches in this CAD model.

```csharp
public static int SketchCount(this ComWrapper<ICadIpcModel> modelCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcModel](CADIPC.Model.ICadIpcModel.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADIPC_DotnetHelper_CadApiModelHelper_Sketches_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcModel__"></a> Sketches\(ComWrapper<ICadIpcModel\>\)

Enumerate existing sketches in index order. The caller must dispose each returned wrapper.
Keep the model alive and do not change the sketch collection during enumeration.

```csharp
public static IEnumerable<ComWrapper<ICadIpcSketch>> Sketches(this ComWrapper<ICadIpcModel> modelCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcModel](CADIPC.Model.ICadIpcModel.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSketch](CADIPC.Model.ICadIpcSketch.md)\>\>

