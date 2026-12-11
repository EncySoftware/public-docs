# <a id="CAMIPC_DotnetHelper_SimulationSceneHelper"></a> Class SimulationSceneHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcSimulationScene](CAMIPC.SimulationScene.ICamIpcSimulationScene.md) and its objects and frames.

```csharp
public static class SimulationSceneHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SimulationSceneHelper](CAMIPC.DotnetHelper.SimulationSceneHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_SimulationSceneHelper_AsMesh_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SimulationScene_ICamIpcSimulationSceneObject__"></a> AsMesh\(ComWrapper<ICamIpcSimulationSceneObject\>\)

The triangles of the object. The wrapper is null for an object without triangles.

```csharp
public static ComWrapper<ICamIpcSimulationSceneMesh> AsMesh(this ComWrapper<ICamIpcSimulationSceneObject> objectCom)
```

#### Parameters

`objectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulationSceneObject](CAMIPC.SimulationScene.ICamIpcSimulationSceneObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulationSceneMesh](CAMIPC.SimulationScene.ICamIpcSimulationSceneMesh.md)\>

### <a id="CAMIPC_DotnetHelper_SimulationSceneHelper_AsPolyline_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SimulationScene_ICamIpcSimulationSceneObject__"></a> AsPolyline\(ComWrapper<ICamIpcSimulationSceneObject\>\)

The polyline of the object. The wrapper is null for an object without a polyline.

```csharp
public static ComWrapper<ICamIpcSimulationScenePolyline> AsPolyline(this ComWrapper<ICamIpcSimulationSceneObject> objectCom)
```

#### Parameters

`objectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulationSceneObject](CAMIPC.SimulationScene.ICamIpcSimulationSceneObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulationScenePolyline](CAMIPC.SimulationScene.ICamIpcSimulationScenePolyline.md)\>

### <a id="CAMIPC_DotnetHelper_SimulationSceneHelper_AsSimulationScene_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Project_ICamIpcProject__"></a> AsSimulationScene\(ComWrapper<ICamIpcProject\>\)

Simulation scene of the project. The wrapper is null when the project has no scene — check IsNull.

```csharp
public static ComWrapper<ICamIpcSimulationScene> AsSimulationScene(this ComWrapper<ICamIpcProject> projectCom)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulationScene](CAMIPC.SimulationScene.ICamIpcSimulationScene.md)\>

### <a id="CAMIPC_DotnetHelper_SimulationSceneHelper_Color_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SimulationScene_ICamIpcSimulationSceneObject__"></a> Color\(ComWrapper<ICamIpcSimulationSceneObject\>\)

Color as $00BBGGRR.

```csharp
public static int Color(this ComWrapper<ICamIpcSimulationSceneObject> objectCom)
```

#### Parameters

`objectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulationSceneObject](CAMIPC.SimulationScene.ICamIpcSimulationSceneObject.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_SimulationSceneHelper_FirstPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SimulationScene_ICamIpcSimulationScenePolyline__"></a> FirstPoint\(ComWrapper<ICamIpcSimulationScenePolyline\>\)

Index of the first point the polyline data carry.

```csharp
public static int FirstPoint(this ComWrapper<ICamIpcSimulationScenePolyline> polylineCom)
```

#### Parameters

`polylineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulationScenePolyline](CAMIPC.SimulationScene.ICamIpcSimulationScenePolyline.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_SimulationSceneHelper_Generation_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SimulationScene_ICamIpcSimulationScene__"></a> Generation\(ComWrapper<ICamIpcSimulationScene\>\)

Generation of the scene: it grows each time the objects are collected again.

```csharp
public static int Generation(this ComWrapper<ICamIpcSimulationScene> sceneCom)
```

#### Parameters

`sceneCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulationScene](CAMIPC.SimulationScene.ICamIpcSimulationScene.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_SimulationSceneHelper_GetSceneObject_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SimulationScene_ICamIpcSimulationScene__System_Int32_System_Int32_System_Int32_"></a> GetSceneObject\(ComWrapper<ICamIpcSimulationScene\>, int, int, int\)

Scene object at index of the generation with its whole content, as it is at the moment of the call. The
wrapper is null when the scene has another generation by now — check IsNull and read the scene again after
SimulationSceneChanged. For a polyline the points come from firstPoint on: a client that keeps the points it
has read asks only for the new ones.

```csharp
public static ComWrapper<ICamIpcSimulationSceneObject> GetSceneObject(this ComWrapper<ICamIpcSimulationScene> sceneCom, int index, int generation, int firstPoint = 0)
```

#### Parameters

`sceneCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulationScene](CAMIPC.SimulationScene.ICamIpcSimulationScene.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`generation` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`firstPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulationSceneObject](CAMIPC.SimulationScene.ICamIpcSimulationSceneObject.md)\>

### <a id="CAMIPC_DotnetHelper_SimulationSceneHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SimulationScene_ICamIpcSimulationSceneObject__"></a> Id\(ComWrapper<ICamIpcSimulationSceneObject\>\)

Identifier of the object.

```csharp
public static string Id(this ComWrapper<ICamIpcSimulationSceneObject> objectCom)
```

#### Parameters

`objectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulationSceneObject](CAMIPC.SimulationScene.ICamIpcSimulationSceneObject.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_SimulationSceneHelper_Kind_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SimulationScene_ICamIpcSimulationSceneObject__"></a> Kind\(ComWrapper<ICamIpcSimulationSceneObject\>\)

What the object is.

```csharp
public static TCamApiSimulationSceneObjectKind Kind(this ComWrapper<ICamIpcSimulationSceneObject> objectCom)
```

#### Parameters

`objectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulationSceneObject](CAMIPC.SimulationScene.ICamIpcSimulationSceneObject.md)\>

#### Returns

 [TCamApiSimulationSceneObjectKind](CAMAPI.SimulationScene.TCamApiSimulationSceneObjectKind.md)

### <a id="CAMIPC_DotnetHelper_SimulationSceneHelper_ParentNodeId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SimulationScene_ICamIpcSimulationSceneObject__"></a> ParentNodeId\(ComWrapper<ICamIpcSimulationSceneObject\>\)

Id of the node whose system holds the vertices; empty for a node itself.

```csharp
public static string ParentNodeId(this ComWrapper<ICamIpcSimulationSceneObject> objectCom)
```

#### Parameters

`objectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulationSceneObject](CAMIPC.SimulationScene.ICamIpcSimulationSceneObject.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_SimulationSceneHelper_ReadChangedObjects_CAMIPC_SimulationScene_ICamIpcSimulationSceneFrame_"></a> ReadChangedObjects\(ICamIpcSimulationSceneFrame\)

Changed objects of the frame: index in the scene and revision.

```csharp
public static (int Index, int Revision)[] ReadChangedObjects(this ICamIpcSimulationSceneFrame frame)
```

#### Parameters

`frame` [ICamIpcSimulationSceneFrame](CAMIPC.SimulationScene.ICamIpcSimulationSceneFrame.md)

#### Returns

 \([int](https://learn.microsoft.com/dotnet/api/system.int32) [Index](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.int32,system.int32\-.index), [int](https://learn.microsoft.com/dotnet/api/system.int32) [Revision](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.int32,system.int32\-.revision)\)\[\]

### <a id="CAMIPC_DotnetHelper_SimulationSceneHelper_ReadNodeMatrices_CAMIPC_SimulationScene_ICamIpcSimulationSceneFrame_"></a> ReadNodeMatrices\(ICamIpcSimulationSceneFrame\)

World matrices of the nodes in the frame: 16 doubles per node, row by row for row vectors.

```csharp
public static double[] ReadNodeMatrices(this ICamIpcSimulationSceneFrame frame)
```

#### Parameters

`frame` [ICamIpcSimulationSceneFrame](CAMIPC.SimulationScene.ICamIpcSimulationSceneFrame.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)\[\]

### <a id="CAMIPC_DotnetHelper_SimulationSceneHelper_ReadPoints_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SimulationScene_ICamIpcSimulationScenePolyline__"></a> ReadPoints\(ComWrapper<ICamIpcSimulationScenePolyline\>\)

Points of the polyline from FirstPoint on: X, Y, Z per point, and 1 per rapid move to the point.

```csharp
public static (float[] Coords, byte[] RapidFlags) ReadPoints(this ComWrapper<ICamIpcSimulationScenePolyline> polylineCom)
```

#### Parameters

`polylineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulationScenePolyline](CAMIPC.SimulationScene.ICamIpcSimulationScenePolyline.md)\>

#### Returns

 \([float](https://learn.microsoft.com/dotnet/api/system.single)\[\] [Coords](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.single\[\],system.byte\[\]\-.coords), [byte](https://learn.microsoft.com/dotnet/api/system.byte)\[\] [RapidFlags](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.single\[\],system.byte\[\]\-.rapidflags)\)

### <a id="CAMIPC_DotnetHelper_SimulationSceneHelper_ReadTriangles_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SimulationScene_ICamIpcSimulationSceneMesh__"></a> ReadTriangles\(ComWrapper<ICamIpcSimulationSceneMesh\>\)

Triangles of the mesh: three vertex indices per triangle.

```csharp
public static int[] ReadTriangles(this ComWrapper<ICamIpcSimulationSceneMesh> meshCom)
```

#### Parameters

`meshCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulationSceneMesh](CAMIPC.SimulationScene.ICamIpcSimulationSceneMesh.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)\[\]

### <a id="CAMIPC_DotnetHelper_SimulationSceneHelper_ReadVertices_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SimulationScene_ICamIpcSimulationSceneMesh__"></a> ReadVertices\(ComWrapper<ICamIpcSimulationSceneMesh\>\)

Vertices of the mesh: X, Y, Z per vertex and the unit normal per vertex, as 32-bit floats.

```csharp
public static (float[] Coords, float[] Normals) ReadVertices(this ComWrapper<ICamIpcSimulationSceneMesh> meshCom)
```

#### Parameters

`meshCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulationSceneMesh](CAMIPC.SimulationScene.ICamIpcSimulationSceneMesh.md)\>

#### Returns

 \([float](https://learn.microsoft.com/dotnet/api/system.single)\[\] [Coords](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.single\[\],system.single\[\]\-.coords), [float](https://learn.microsoft.com/dotnet/api/system.single)\[\] [Normals](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.single\[\],system.single\[\]\-.normals)\)

### <a id="CAMIPC_DotnetHelper_SimulationSceneHelper_RegisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SimulationScene_ICamIpcSimulationScene__System_String_CAMIPC_EventHandler_ICamIpcEventHandler_CAMIPC_EventHandler_ICamIpcEventListener_"></a> RegisterHandler\(ComWrapper<ICamIpcSimulationScene\>, string, ICamIpcEventHandler, ICamIpcEventListener?\)

Register a handler of the scene events. The handler implements [ICamIpcEventHandler](CAMIPC.EventHandler.ICamIpcEventHandler.md) and
[ICamIpcHandlerSimulationSceneChanged](CAMIPC.SimulationScene.ICamIpcHandlerSimulationSceneChanged.md), [ICamIpcHandlerSimulationSceneFrame](CAMIPC.SimulationScene.ICamIpcHandlerSimulationSceneFrame.md) or
both; a null listener means the default one.

```csharp
public static void RegisterHandler(this ComWrapper<ICamIpcSimulationScene> sceneCom, string handlerIdent, ICamIpcEventHandler handler, ICamIpcEventListener? listener)
```

#### Parameters

`sceneCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulationScene](CAMIPC.SimulationScene.ICamIpcSimulationScene.md)\>

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`handler` [ICamIpcEventHandler](CAMIPC.EventHandler.ICamIpcEventHandler.md)

`listener` [ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)?

### <a id="CAMIPC_DotnetHelper_SimulationSceneHelper_Revision_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SimulationScene_ICamIpcSimulationSceneObject__"></a> Revision\(ComWrapper<ICamIpcSimulationSceneObject\>\)

Revision of the state the object describes.

```csharp
public static int Revision(this ComWrapper<ICamIpcSimulationSceneObject> objectCom)
```

#### Parameters

`objectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulationSceneObject](CAMIPC.SimulationScene.ICamIpcSimulationSceneObject.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_SimulationSceneHelper_SceneObjectCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SimulationScene_ICamIpcSimulationScene__"></a> SceneObjectCount\(ComWrapper<ICamIpcSimulationScene\>\)

Number of scene objects.

```csharp
public static int SceneObjectCount(this ComWrapper<ICamIpcSimulationScene> sceneCom)
```

#### Parameters

`sceneCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulationScene](CAMIPC.SimulationScene.ICamIpcSimulationScene.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_SimulationSceneHelper_UnregisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SimulationScene_ICamIpcSimulationScene__System_String_"></a> UnregisterHandler\(ComWrapper<ICamIpcSimulationScene\>, string\)

Stop sending the scene to the handler registered with handlerIdent.

```csharp
public static void UnregisterHandler(this ComWrapper<ICamIpcSimulationScene> sceneCom, string handlerIdent)
```

#### Parameters

`sceneCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulationScene](CAMIPC.SimulationScene.ICamIpcSimulationScene.md)\>

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

