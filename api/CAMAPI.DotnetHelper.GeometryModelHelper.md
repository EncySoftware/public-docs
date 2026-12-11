# <a id="CAMAPI_DotnetHelper_GeometryModelHelper"></a> Class GeometryModelHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper functions for [ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)

```csharp
public static class GeometryModelHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GeometryModelHelper](CAMAPI.DotnetHelper.GeometryModelHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_GeometryModelHelper_ActiveNode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryModel__"></a> ActiveNode\(ComWrapper<ICAMAPIGeometryModel\>\)

Active node of geometry tree

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> ActiveNode(this ComWrapper<ICAMAPIGeometryModel> modelCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelHelper_AddCadGroup_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryModel__System_String_System_Nullable_STTypes_TST3DMatrix__"></a> AddCadGroup\(ComWrapper<ICAMAPIGeometryModel\>, string, TST3DMatrix?\)

Add a CAD-typed group node (a fresh GeCAD model) to geometry tree.
The returned tree node can be cast to <code>ICadApiModel</code> via
<code>AsCadModel()</code> from CADAPI.DotnetHelper.
<code class="paramref">lcs</code> sets the local coordinate system of the new
CAD group (orientation/position relative to its parent). When null,
identity is used — the CAD group is aligned with world coordinates.

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> AddCadGroup(this ComWrapper<ICAMAPIGeometryModel> modelCom, string name, TST3DMatrix? lcs = null)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`lcs` [TST3DMatrix](STTypes.TST3DMatrix.md)?

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelHelper_AddGroup_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryModel__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> AddGroup\(ComWrapper<ICAMAPIGeometryModel\>, ComWrapper<ICAMAPIGeometryTreeNode\>?\)

Add empty group node to geometry tree

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> AddGroup(this ComWrapper<ICAMAPIGeometryModel> modelCom, ComWrapper<ICAMAPIGeometryTreeNode>? node = null)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>?

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelHelper_AddScadDrawing_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryModel__System_String_System_Nullable_STTypes_TST3DMatrix__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> AddScadDrawing\(ComWrapper<ICAMAPIGeometryModel\>, string, TST3DMatrix?, ComWrapper<ICAMAPIGeometryTreeNode\>?\)

Create a SCAD drawing without changing selection or active nodes.
            Matrix places its first plane; null uses identity. No SCAD Undo step is added.

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> AddScadDrawing(this ComWrapper<ICAMAPIGeometryModel> geometry, string name, TST3DMatrix? matrix = null, ComWrapper<ICAMAPIGeometryTreeNode>? parent = null)
```

#### Parameters

`geometry` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)?

`parent` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>?

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelHelper_DeleteNode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryModel__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> DeleteNode\(ComWrapper<ICAMAPIGeometryModel\>, ComWrapper<ICAMAPIGeometryTreeNode\>\)

Delete node with its children from geometry tree. Operation job assignments and the feature finder
learn of it as after the Delete button; the selection and the copy buffer change only if they hold
deleted nodes. Throws, nothing deleted, if the node is deleted only with others: predefined, a body
edge or vertex, a part of a CAD body, an undeletable sketch curve or point, a node of an old sketch.

```csharp
public static void DeleteNode(this ComWrapper<ICAMAPIGeometryModel> modelCom, ComWrapper<ICAMAPIGeometryTreeNode> node)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelHelper_DeselectAll_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryModel__"></a> DeselectAll\(ComWrapper<ICAMAPIGeometryModel\>\)

Deselect all nodes in the geometry tree

```csharp
public static void DeselectAll(this ComWrapper<ICAMAPIGeometryModel> modelCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelHelper_EnumerateNodes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryModel__"></a> EnumerateNodes\(ComWrapper<ICAMAPIGeometryModel\>\)

List all nodes in geometry model, depth first.
Each yielded node is disposed before the iterator advances, so only one
node wrapper is live at a time (no accumulation along the recursion path).

```csharp
public static IEnumerable<ComWrapper<ICAMAPIGeometryTreeNode>> EnumerateNodes(this ComWrapper<ICAMAPIGeometryModel> it)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>\>

### <a id="CAMAPI_DotnetHelper_GeometryModelHelper_ExportSelectedToDXF_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryModel__System_String_"></a> ExportSelectedToDXF\(ComWrapper<ICAMAPIGeometryModel\>, string\)

Save selected elements to DXF file

```csharp
public static void ExportSelectedToDXF(this ComWrapper<ICAMAPIGeometryModel> modelCom, string fileName)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_GeometryModelHelper_ExportSelectedToOSD_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryModel__System_String_"></a> ExportSelectedToOSD\(ComWrapper<ICAMAPIGeometryModel\>, string\)

Save selected elements to OSD file

```csharp
public static void ExportSelectedToOSD(this ComWrapper<ICAMAPIGeometryModel> modelCom, string fileName)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_GeometryModelHelper_ExportSelectedToSTL_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryModel__System_String_"></a> ExportSelectedToSTL\(ComWrapper<ICAMAPIGeometryModel\>, string\)

Save selected elements to STL file

```csharp
public static void ExportSelectedToSTL(this ComWrapper<ICAMAPIGeometryModel> modelCom, string fileName)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_GeometryModelHelper_ExportSelectedToStep_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryModel__System_String_"></a> ExportSelectedToStep\(ComWrapper<ICAMAPIGeometryModel\>, string\)

Save selected elements to STEP file (experimental)

```csharp
public static void ExportSelectedToStep(this ComWrapper<ICAMAPIGeometryModel> modelCom, string fileName)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_GeometryModelHelper_FindByFullName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryModel__System_String_"></a> FindByFullName\(ComWrapper<ICAMAPIGeometryModel\>, string\)

Find node in geometry tree by full name

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> FindByFullName(this ComWrapper<ICAMAPIGeometryModel> modelCom, string fullName)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

`fullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelHelper_GetFaceListOfSelected_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryModel__"></a> GetFaceListOfSelected\(ComWrapper<ICAMAPIGeometryModel\>\)

Get face list of selected nodes

```csharp
public static ComWrapper<ICamApiFaceList> GetFaceListOfSelected(this ComWrapper<ICAMAPIGeometryModel> modelCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelHelper_GetNodes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryModel__"></a> GetNodes\(ComWrapper<ICAMAPIGeometryModel\>\)

Get iterator for geometry tree nodes

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNodeIterator> GetNodes(this ComWrapper<ICAMAPIGeometryModel> modelCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNodeIterator](CAMAPI.GeomModel.ICAMAPIGeometryTreeNodeIterator.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelHelper_RootNode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryModel__"></a> RootNode\(ComWrapper<ICAMAPIGeometryModel\>\)

Root node of geometry tree

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> RootNode(this ComWrapper<ICAMAPIGeometryModel> modelCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelHelper_SaveToEtalonReceiver_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryModel__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_EtalonProject_ICAMAPIProjectEtalonReceiver__"></a> SaveToEtalonReceiver\(ComWrapper<ICAMAPIGeometryModel\>, ComWrapper<ICAMAPIProjectEtalonReceiver\>\)

Save this instance of model to etalon receiver to compare it in unit tests

```csharp
public static void SaveToEtalonReceiver(this ComWrapper<ICAMAPIGeometryModel> modelCom, ComWrapper<ICAMAPIProjectEtalonReceiver> etalonReceiver)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

`etalonReceiver` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIProjectEtalonReceiver](CAMAPI.EtalonProject.ICAMAPIProjectEtalonReceiver.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelHelper_SetActiveNode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryModel__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> SetActiveNode\(ComWrapper<ICAMAPIGeometryModel\>, ComWrapper<ICAMAPIGeometryTreeNode\>\)

Set active node of geometry tree

```csharp
public static void SetActiveNode(this ComWrapper<ICAMAPIGeometryModel> modelCom, ComWrapper<ICAMAPIGeometryTreeNode> node)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelHelper_SetVisibleByFullNames_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryModel__System_Collections_Generic_IEnumerable_System_String__System_Boolean_"></a> SetVisibleByFullNames\(ComWrapper<ICAMAPIGeometryModel\>, IEnumerable<string\>, bool\)

Set Visible of every node named in fullNames, with the same effect as setting it on each node: hiding or
showing a folder does the same to the nodes under it, and showing a node shows its parent folders too. The
view is redrawn and the window updated once for the whole list. Names are full names as FindByFullName takes
them; a repeated name counts once and an empty list changes nothing. Throws, nothing changed, if a name
matches no node; the message lists such names.

```csharp
public static void SetVisibleByFullNames(this ComWrapper<ICAMAPIGeometryModel> modelCom, IEnumerable<string> fullNames, bool visible)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

`fullNames` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

`visible` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GeometryModelHelper_Transform_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryModel__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__STTypes_TST3DMatrix_"></a> Transform\(ComWrapper<ICAMAPIGeometryModel\>, ComWrapper<ICAMAPIGeometryTreeNode\>, TST3DMatrix\)

Transform geometry node by specified matrix

```csharp
public static void Transform(this ComWrapper<ICAMAPIGeometryModel> modelCom, ComWrapper<ICAMAPIGeometryTreeNode> geometryNode, TST3DMatrix matrix)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

`geometryNode` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_GeometryModelHelper_TryAddScadDrawing_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryModel__System_String_System_Nullable_STTypes_TST3DMatrix__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__CAMAPI_ResultStatus_TResultStatus__"></a> TryAddScadDrawing\(ComWrapper<ICAMAPIGeometryModel\>, string, TST3DMatrix?, ComWrapper<ICAMAPIGeometryTreeNode\>?, out TResultStatus\)

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> TryAddScadDrawing(this ComWrapper<ICAMAPIGeometryModel> geometry, string name, TST3DMatrix? matrix, ComWrapper<ICAMAPIGeometryTreeNode>? parent, out TResultStatus status)
```

#### Parameters

`geometry` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)?

`parent` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>?

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

