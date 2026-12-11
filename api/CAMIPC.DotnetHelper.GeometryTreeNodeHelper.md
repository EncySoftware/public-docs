# <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper"></a> Class GeometryTreeNodeHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

```csharp
public static class GeometryTreeNodeHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GeometryTreeNodeHelper](CAMIPC.DotnetHelper.GeometryTreeNodeHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_AddParam_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__System_String_CAMAPI_ResultStatus_TCAMAPIGeomParamType_System_String_"></a> AddParam\(ComWrapper<ICamIpcGeometryTreeNode\>, string, TCAMAPIGeomParamType, string\)

Add or overwrite a user parameter. Throws if name is reserved for system use.

```csharp
public static void AddParam(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom, string name, TCAMAPIGeomParamType paramType, string value)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`paramType` [TCAMAPIGeomParamType](CAMAPI.ResultStatus.TCAMAPIGeomParamType.md)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_Child_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__"></a> Child\(ComWrapper<ICamIpcGeometryTreeNode\>\)

Child node of current node

```csharp
public static ComWrapper<ICamIpcGeometryTreeNode> Child(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_DeleteParam_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__System_String_"></a> DeleteParam\(ComWrapper<ICamIpcGeometryTreeNode\>, string\)

Delete a user parameter by name. Returns false if not found. Throws if system param.

```csharp
public static bool DeleteParam(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom, string name)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_DisplayName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__"></a> DisplayName\(ComWrapper<ICamIpcGeometryTreeNode\>\)

Name of the node as the user sees it in the geometry tree — Name stays the identifier
the node was imported or created with, this one is what renaming changes

```csharp
public static string DisplayName(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_DoubleNormal_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__"></a> DoubleNormal\(ComWrapper<ICamIpcGeometryTreeNode\>\)

Double-sided rendering flag

```csharp
public static bool DoubleNormal(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_EnumerateChildren_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__"></a> EnumerateChildren\(ComWrapper<ICamIpcGeometryTreeNode\>\)

Enumerate only direct child nodes.
Each item is disposed by the enumerator after the caller's loop body — do not dispose manually.

```csharp
public static IEnumerable<ComWrapper<ICamIpcGeometryTreeNode>> EnumerateChildren(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>\>

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_FullName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__"></a> FullName\(ComWrapper<ICamIpcGeometryTreeNode\>\)

Node full name

```csharp
public static string FullName(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_GeometryEntity_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__"></a> GeometryEntity\(ComWrapper<ICamIpcGeometryTreeNode\>\)

Geometry data stored at node

```csharp
public static ComWrapper<ICamIpcGeometryEntity> GeometryEntity(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryEntity](CAMIPC.GeomModel.ICamIpcGeometryEntity.md)\>

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_GetDrawingFolder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__"></a> GetDrawingFolder\(ComWrapper<ICamIpcGeometryTreeNode\>\)

Folder where the Import button of the geometry panel puts a new drawing when this node is the active one:
this node when it is a folder, otherwise its nearest parent folder outside CAD models and sketches; with no
folder above, the model root.

```csharp
public static ComWrapper<ICamIpcGeometryTreeNode> GetDrawingFolder(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_GetParamName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__System_Int32_"></a> GetParamName\(ComWrapper<ICamIpcGeometryTreeNode\>, int\)

Name of parameter at given index

```csharp
public static string GetParamName(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom, int index)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_GetParamType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__System_Int32_"></a> GetParamType\(ComWrapper<ICamIpcGeometryTreeNode\>, int\)

Type of parameter at given index

```csharp
public static TCAMAPIGeomParamType GetParamType(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom, int index)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TCAMAPIGeomParamType](CAMAPI.ResultStatus.TCAMAPIGeomParamType.md)

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_GetParamValue_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__System_Int32_"></a> GetParamValue\(ComWrapper<ICamIpcGeometryTreeNode\>, int\)

String value of parameter at given index

```csharp
public static string GetParamValue(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom, int index)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_MoveTo_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__System_Boolean_"></a> MoveTo\(ComWrapper<ICamIpcGeometryTreeNode\>, ComWrapper<ICamIpcGeometryTreeNode\>, bool\)

Move the node into another folder of the same model tree, or copy it there with its sub-tree
when asCopy is true, as Ctrl+C and Ctrl+V do. Returns the moved node or its copy. Throws if the
move or copy is not allowed.

```csharp
public static ComWrapper<ICamIpcGeometryTreeNode> MoveTo(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom, ComWrapper<ICamIpcGeometryTreeNode> targetFolderCom, bool asCopy = false)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

`targetFolderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

`asCopy` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__"></a> Name\(ComWrapper<ICamIpcGeometryTreeNode\>\)

Node name

```csharp
public static string Name(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_ParamsCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__"></a> ParamsCount\(ComWrapper<ICamIpcGeometryTreeNode\>\)

Number of user-defined parameters attached to this node

```csharp
public static int ParamsCount(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_Parent_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__"></a> Parent\(ComWrapper<ICamIpcGeometryTreeNode\>\)

Parent node of current node

```csharp
public static ComWrapper<ICamIpcGeometryTreeNode> Parent(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_Selected_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__"></a> Selected\(ComWrapper<ICamIpcGeometryTreeNode\>\)

Is node selected

```csharp
public static bool Selected(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_SetDisplayName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__System_String_"></a> SetDisplayName\(ComWrapper<ICamIpcGeometryTreeNode\>, string\)

Rename the node, the same way the name field of the geometry properties panel does.
Throws if the name is already used by a sibling node.

```csharp
public static void SetDisplayName(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom, string value)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_SetDoubleNormal_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__System_Boolean_"></a> SetDoubleNormal\(ComWrapper<ICamIpcGeometryTreeNode\>, bool\)

Set double-sided rendering flag

```csharp
public static void SetDoubleNormal(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom, bool value)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_SetSelected_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__System_Boolean_"></a> SetSelected\(ComWrapper<ICamIpcGeometryTreeNode\>, bool\)

Set node selected state

```csharp
public static void SetSelected(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom, bool value)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_SetVisMeshU_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__System_Int32_"></a> SetVisMeshU\(ComWrapper<ICamIpcGeometryTreeNode\>, int\)

Set isoparametric curves count in U direction

```csharp
public static void SetVisMeshU(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom, int value)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_SetVisMeshV_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__System_Int32_"></a> SetVisMeshV\(ComWrapper<ICamIpcGeometryTreeNode\>, int\)

Set isoparametric curves count in V direction

```csharp
public static void SetVisMeshV(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom, int value)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_SetVisTol_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__System_Double_"></a> SetVisTol\(ComWrapper<ICamIpcGeometryTreeNode\>, double\)

Set visual tessellation tolerance

```csharp
public static void SetVisTol(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom, double value)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_SetVisible_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__System_Boolean_"></a> SetVisible\(ComWrapper<ICamIpcGeometryTreeNode\>, bool\)

Set node visible state

```csharp
public static void SetVisible(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom, bool value)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_Sibling_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__"></a> Sibling\(ComWrapper<ICamIpcGeometryTreeNode\>\)

Sibling node of current node

```csharp
public static ComWrapper<ICamIpcGeometryTreeNode> Sibling(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_VisMeshU_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__"></a> VisMeshU\(ComWrapper<ICamIpcGeometryTreeNode\>\)

Isoparametric curves count in U direction

```csharp
public static int VisMeshU(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_VisMeshV_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__"></a> VisMeshV\(ComWrapper<ICamIpcGeometryTreeNode\>\)

Isoparametric curves count in V direction

```csharp
public static int VisMeshV(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_VisTol_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__"></a> VisTol\(ComWrapper<ICamIpcGeometryTreeNode\>\)

Visual tessellation tolerance

```csharp
public static double VisTol(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeHelper_Visible_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__"></a> Visible\(ComWrapper<ICamIpcGeometryTreeNode\>\)

Is node visible

```csharp
public static bool Visible(this ComWrapper<ICamIpcGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

