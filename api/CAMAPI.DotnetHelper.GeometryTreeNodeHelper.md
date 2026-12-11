# <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper"></a> Class GeometryTreeNodeHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

```csharp
public static class GeometryTreeNodeHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GeometryTreeNodeHelper](CAMAPI.DotnetHelper.GeometryTreeNodeHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_AddParam_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__System_String_CAMAPI_ResultStatus_TCAMAPIGeomParamType_System_String_"></a> AddParam\(ComWrapper<ICAMAPIGeometryTreeNode\>, string, TCAMAPIGeomParamType, string\)

Add or overwrite a user parameter. Throws if name is reserved for system use.

```csharp
public static void AddParam(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom, string name, TCAMAPIGeomParamType paramType, string value)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`paramType` [TCAMAPIGeomParamType](CAMAPI.ResultStatus.TCAMAPIGeomParamType.md)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_Child_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> Child\(ComWrapper<ICAMAPIGeometryTreeNode\>\)

Child node of current node

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> Child(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_DeleteParam_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__System_String_"></a> DeleteParam\(ComWrapper<ICAMAPIGeometryTreeNode\>, string\)

Delete a user parameter by name. Returns false if not found. Throws if system param.

```csharp
public static bool DeleteParam(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom, string name)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_DisplayName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> DisplayName\(ComWrapper<ICAMAPIGeometryTreeNode\>\)

Name of the node as the user sees it in the geometry tree — Name stays the identifier
the node was imported or created with, this one is what renaming changes

```csharp
public static string DisplayName(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_DoubleNormal_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> DoubleNormal\(ComWrapper<ICAMAPIGeometryTreeNode\>\)

Double-sided rendering flag

```csharp
public static bool DoubleNormal(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_EnumerateChildren_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> EnumerateChildren\(ComWrapper<ICAMAPIGeometryTreeNode\>\)

Enumerate only directive child nodes.
Each item is disposed by the enumerator after the caller's loop body — do not dispose manually.

```csharp
public static IEnumerable<ComWrapper<ICAMAPIGeometryTreeNode>> EnumerateChildren(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>\>

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_FullName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> FullName\(ComWrapper<ICAMAPIGeometryTreeNode\>\)

Node full name

```csharp
public static string FullName(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_GeometryEntity_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> GeometryEntity\(ComWrapper<ICAMAPIGeometryTreeNode\>\)

Geometry data stored at node

```csharp
public static ComWrapper<ICAMAPIGeometryEntity> GeometryEntity(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryEntity](CAMAPI.GeomModel.ICAMAPIGeometryEntity.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_GetDrawingFolder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> GetDrawingFolder\(ComWrapper<ICAMAPIGeometryTreeNode\>\)

Folder where the Import button of the geometry panel puts a new drawing when this node is the active one:
this node when it is a folder, otherwise its nearest parent folder outside CAD models and sketches; with no
folder above, the model root.

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> GetDrawingFolder(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_GetParamName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__System_Int32_"></a> GetParamName\(ComWrapper<ICAMAPIGeometryTreeNode\>, int\)

Name of parameter at given index

```csharp
public static string GetParamName(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom, int index)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_GetParamType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__System_Int32_"></a> GetParamType\(ComWrapper<ICAMAPIGeometryTreeNode\>, int\)

Type of parameter at given index

```csharp
public static TCAMAPIGeomParamType GetParamType(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom, int index)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TCAMAPIGeomParamType](CAMAPI.ResultStatus.TCAMAPIGeomParamType.md)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_GetParamValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__System_Int32_"></a> GetParamValue\(ComWrapper<ICAMAPIGeometryTreeNode\>, int\)

String value of parameter at given index

```csharp
public static string GetParamValue(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom, int index)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_MoveTo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__System_Boolean_"></a> MoveTo\(ComWrapper<ICAMAPIGeometryTreeNode\>, ComWrapper<ICAMAPIGeometryTreeNode\>, bool\)

Move the node into another folder of the same model tree, or copy it there with its sub-tree
when asCopy is true, as Ctrl+C and Ctrl+V do. Returns the moved node or its copy. Throws if the
move or copy is not allowed.

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> MoveTo(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom, ComWrapper<ICAMAPIGeometryTreeNode> targetFolderCom, bool asCopy = false)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

`targetFolderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

`asCopy` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> Name\(ComWrapper<ICAMAPIGeometryTreeNode\>\)

Node name

```csharp
public static string Name(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_ParamsCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> ParamsCount\(ComWrapper<ICAMAPIGeometryTreeNode\>\)

Number of user-defined parameters attached to this node

```csharp
public static int ParamsCount(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_Parent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> Parent\(ComWrapper<ICAMAPIGeometryTreeNode\>\)

Parent node of current node

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> Parent(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_Selected_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> Selected\(ComWrapper<ICAMAPIGeometryTreeNode\>\)

Is node selected

```csharp
public static bool Selected(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_SetDisplayName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__System_String_"></a> SetDisplayName\(ComWrapper<ICAMAPIGeometryTreeNode\>, string\)

Rename the node, the same way the name field of the geometry properties panel does.
The name must be unique among the siblings of the node, otherwise the rename is refused.

```csharp
public static void SetDisplayName(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom, string value)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_SetDoubleNormal_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__System_Boolean_"></a> SetDoubleNormal\(ComWrapper<ICAMAPIGeometryTreeNode\>, bool\)

Set double-sided rendering flag

```csharp
public static void SetDoubleNormal(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom, bool value)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_SetSelected_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__System_Boolean_"></a> SetSelected\(ComWrapper<ICAMAPIGeometryTreeNode\>, bool\)

Set node selected state

```csharp
public static void SetSelected(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom, bool value)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_SetVisMeshU_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__System_Int32_"></a> SetVisMeshU\(ComWrapper<ICAMAPIGeometryTreeNode\>, int\)

Set isoparametric curves count in U direction

```csharp
public static void SetVisMeshU(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom, int value)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_SetVisMeshV_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__System_Int32_"></a> SetVisMeshV\(ComWrapper<ICAMAPIGeometryTreeNode\>, int\)

Set isoparametric curves count in V direction

```csharp
public static void SetVisMeshV(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom, int value)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_SetVisTol_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__System_Double_"></a> SetVisTol\(ComWrapper<ICAMAPIGeometryTreeNode\>, double\)

Set visual tessellation tolerance

```csharp
public static void SetVisTol(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom, double value)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_SetVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__System_Boolean_"></a> SetVisible\(ComWrapper<ICAMAPIGeometryTreeNode\>, bool\)

Set node visible state

```csharp
public static void SetVisible(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom, bool value)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_Sibling_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> Sibling\(ComWrapper<ICAMAPIGeometryTreeNode\>\)

Sibling node of current node

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> Sibling(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_VisMeshU_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> VisMeshU\(ComWrapper<ICAMAPIGeometryTreeNode\>\)

Isoparametric curves count in U direction

```csharp
public static int VisMeshU(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_VisMeshV_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> VisMeshV\(ComWrapper<ICAMAPIGeometryTreeNode\>\)

Isoparametric curves count in V direction

```csharp
public static int VisMeshV(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_VisTol_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> VisTol\(ComWrapper<ICAMAPIGeometryTreeNode\>\)

Visual tessellation tolerance

```csharp
public static double VisTol(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeHelper_Visible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> Visible\(ComWrapper<ICAMAPIGeometryTreeNode\>\)

Is node visible

```csharp
public static bool Visible(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

