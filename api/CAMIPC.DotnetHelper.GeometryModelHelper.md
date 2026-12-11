# <a id="CAMIPC_DotnetHelper_GeometryModelHelper"></a> Class GeometryModelHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcGeometryModel](CAMIPC.GeomModel.ICamIpcGeometryModel.md)

```csharp
public static class GeometryModelHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GeometryModelHelper](CAMIPC.DotnetHelper.GeometryModelHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_GeometryModelHelper_ActiveNode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryModel__"></a> ActiveNode\(ComWrapper<ICamIpcGeometryModel\>\)

Active node of geometry tree

```csharp
public static ComWrapper<ICamIpcGeometryTreeNode> ActiveNode(this ComWrapper<ICamIpcGeometryModel> modelCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryModel](CAMIPC.GeomModel.ICamIpcGeometryModel.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

### <a id="CAMIPC_DotnetHelper_GeometryModelHelper_AddCadGroup_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryModel__System_String_STTypes_TST3DMatrix_"></a> AddCadGroup\(ComWrapper<ICamIpcGeometryModel\>, string, TST3DMatrix\)

Add a CAD group containing a new editable GeCAD model.

```csharp
public static ComWrapper<ICamIpcGeometryTreeNode> AddCadGroup(this ComWrapper<ICamIpcGeometryModel> modelCom, string name, TST3DMatrix lcs)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryModel](CAMIPC.GeomModel.ICamIpcGeometryModel.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`lcs` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

### <a id="CAMIPC_DotnetHelper_GeometryModelHelper_AddGroup_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryModel__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__"></a> AddGroup\(ComWrapper<ICamIpcGeometryModel\>, ComWrapper<ICamIpcGeometryTreeNode\>?\)

Add empty group node to geometry tree

```csharp
public static ComWrapper<ICamIpcGeometryTreeNode> AddGroup(this ComWrapper<ICamIpcGeometryModel> modelCom, ComWrapper<ICamIpcGeometryTreeNode>? node = null)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryModel](CAMIPC.GeomModel.ICamIpcGeometryModel.md)\>

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>?

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

### <a id="CAMIPC_DotnetHelper_GeometryModelHelper_DeleteNode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryModel__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__"></a> DeleteNode\(ComWrapper<ICamIpcGeometryModel\>, ComWrapper<ICamIpcGeometryTreeNode\>\)

Delete the node from the geometry tree; throws when the model refuses

```csharp
public static void DeleteNode(this ComWrapper<ICamIpcGeometryModel> modelCom, ComWrapper<ICamIpcGeometryTreeNode> nodeCom)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryModel](CAMIPC.GeomModel.ICamIpcGeometryModel.md)\>

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

### <a id="CAMIPC_DotnetHelper_GeometryModelHelper_EnumerateNodes_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryModel__"></a> EnumerateNodes\(ComWrapper<ICamIpcGeometryModel\>\)

List all nodes in geometry model, depth first

```csharp
public static IEnumerable<ComWrapper<ICamIpcGeometryTreeNode>> EnumerateNodes(this ComWrapper<ICamIpcGeometryModel> it)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryModel](CAMIPC.GeomModel.ICamIpcGeometryModel.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>\>

### <a id="CAMIPC_DotnetHelper_GeometryModelHelper_FindByFullName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryModel__System_String_"></a> FindByFullName\(ComWrapper<ICamIpcGeometryModel\>, string\)

Find node in geometry tree by full name

```csharp
public static ComWrapper<ICamIpcGeometryTreeNode> FindByFullName(this ComWrapper<ICamIpcGeometryModel> modelCom, string fullName)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryModel](CAMIPC.GeomModel.ICamIpcGeometryModel.md)\>

`fullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

### <a id="CAMIPC_DotnetHelper_GeometryModelHelper_RegisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryModel__System_String_CAMIPC_EventHandler_ICamIpcEventHandler_CAMIPC_EventHandler_ICamIpcEventListener_"></a> RegisterHandler\(ComWrapper<ICamIpcGeometryModel\>, string, ICamIpcEventHandler, ICamIpcEventListener\)

Register a handler for geometry-model events (e.g. SelectionChanged)

```csharp
public static void RegisterHandler(this ComWrapper<ICamIpcGeometryModel> modelCom, string handlerIdent, ICamIpcEventHandler handler, ICamIpcEventListener listener)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryModel](CAMIPC.GeomModel.ICamIpcGeometryModel.md)\>

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`handler` [ICamIpcEventHandler](CAMIPC.EventHandler.ICamIpcEventHandler.md)

`listener` [ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)

### <a id="CAMIPC_DotnetHelper_GeometryModelHelper_SetActiveNode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryModel__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__"></a> SetActiveNode\(ComWrapper<ICamIpcGeometryModel\>, ComWrapper<ICamIpcGeometryTreeNode\>\)

Set active node of geometry tree. Throws if the node is not a folder.

```csharp
public static void SetActiveNode(this ComWrapper<ICamIpcGeometryModel> modelCom, ComWrapper<ICamIpcGeometryTreeNode> node)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryModel](CAMIPC.GeomModel.ICamIpcGeometryModel.md)\>

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

### <a id="CAMIPC_DotnetHelper_GeometryModelHelper_SetVisibleByFullNames_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryModel__System_Collections_Generic_IEnumerable_System_String__System_Boolean_"></a> SetVisibleByFullNames\(ComWrapper<ICamIpcGeometryModel\>, IEnumerable<string\>, bool\)

Set Visible of every node named in fullNames, with the same effect as setting it on each node: hiding or
showing a folder does the same to the nodes under it, and showing a node shows its parent folders too. The
view is redrawn and the window updated once for the whole list. Names are full names as FindByFullName takes
them; a repeated name counts once and an empty list changes nothing. Throws, nothing changed, if a name
matches no node; the message lists such names.

```csharp
public static void SetVisibleByFullNames(this ComWrapper<ICamIpcGeometryModel> modelCom, IEnumerable<string> fullNames, bool visible)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryModel](CAMIPC.GeomModel.ICamIpcGeometryModel.md)\>

`fullNames` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

`visible` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_GeometryModelHelper_UnregisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryModel__System_String_"></a> UnregisterHandler\(ComWrapper<ICamIpcGeometryModel\>, string\)

Unregister a previously registered geometry-model event handler

```csharp
public static void UnregisterHandler(this ComWrapper<ICamIpcGeometryModel> modelCom, string handlerIdent)
```

#### Parameters

`modelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryModel](CAMIPC.GeomModel.ICamIpcGeometryModel.md)\>

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

