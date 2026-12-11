# <a id="CAMAPI_DotnetHelper_SimulationSceneHelper"></a> Class SimulationSceneHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiSimulationScene](CAMAPI.SimulationScene.ICamApiSimulationScene.md) and its objects and frames.

```csharp
public static class SimulationSceneHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SimulationSceneHelper](CAMAPI.DotnetHelper.SimulationSceneHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_SimulationSceneHelper_AsMesh_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SimulationScene_ICamApiSimulationSceneObject__"></a> AsMesh\(ComWrapper<ICamApiSimulationSceneObject\>\)

The triangles of the object. The wrapper is null for an object without triangles.

```csharp
public static ComWrapper<ICamApiSimulationSceneMesh> AsMesh(this ComWrapper<ICamApiSimulationSceneObject> objectCom)
```

#### Parameters

`objectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationSceneObject](CAMAPI.SimulationScene.ICamApiSimulationSceneObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationSceneMesh](CAMAPI.SimulationScene.ICamApiSimulationSceneMesh.md)\>

### <a id="CAMAPI_DotnetHelper_SimulationSceneHelper_AsPolyline_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SimulationScene_ICamApiSimulationSceneObject__"></a> AsPolyline\(ComWrapper<ICamApiSimulationSceneObject\>\)

The polyline of the object. The wrapper is null for an object without a polyline.

```csharp
public static ComWrapper<ICamApiSimulationScenePolyline> AsPolyline(this ComWrapper<ICamApiSimulationSceneObject> objectCom)
```

#### Parameters

`objectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationSceneObject](CAMAPI.SimulationScene.ICamApiSimulationSceneObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationScenePolyline](CAMAPI.SimulationScene.ICamApiSimulationScenePolyline.md)\>

### <a id="CAMAPI_DotnetHelper_SimulationSceneHelper_AsSimulationScene_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__"></a> AsSimulationScene\(ComWrapper<ICamApiProject\>\)

Simulation scene of the project. The wrapper is null when the project has no scene — check IsNull.

```csharp
public static ComWrapper<ICamApiSimulationScene> AsSimulationScene(this ComWrapper<ICamApiProject> projectCom)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationScene](CAMAPI.SimulationScene.ICamApiSimulationScene.md)\>

### <a id="CAMAPI_DotnetHelper_SimulationSceneHelper_Color_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SimulationScene_ICamApiSimulationSceneObject__"></a> Color\(ComWrapper<ICamApiSimulationSceneObject\>\)

Color as $00BBGGRR.

```csharp
public static int Color(this ComWrapper<ICamApiSimulationSceneObject> objectCom)
```

#### Parameters

`objectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationSceneObject](CAMAPI.SimulationScene.ICamApiSimulationSceneObject.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_SimulationSceneHelper_Generation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SimulationScene_ICamApiSimulationScene__"></a> Generation\(ComWrapper<ICamApiSimulationScene\>\)

Generation of the scene: it grows each time the objects are collected again.

```csharp
public static int Generation(this ComWrapper<ICamApiSimulationScene> sceneCom)
```

#### Parameters

`sceneCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationScene](CAMAPI.SimulationScene.ICamApiSimulationScene.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_SimulationSceneHelper_GetSceneObject_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SimulationScene_ICamApiSimulationScene__System_Int32_System_Int32_"></a> GetSceneObject\(ComWrapper<ICamApiSimulationScene\>, int, int\)

Scene object at index of the generation, as it is at the moment of the call. The wrapper is null when the
scene has another generation by now — check IsNull and read the scene again after SimulationSceneChanged.

```csharp
public static ComWrapper<ICamApiSimulationSceneObject> GetSceneObject(this ComWrapper<ICamApiSimulationScene> sceneCom, int index, int generation)
```

#### Parameters

`sceneCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationScene](CAMAPI.SimulationScene.ICamApiSimulationScene.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`generation` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationSceneObject](CAMAPI.SimulationScene.ICamApiSimulationSceneObject.md)\>

### <a id="CAMAPI_DotnetHelper_SimulationSceneHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SimulationScene_ICamApiSimulationSceneObject__"></a> Id\(ComWrapper<ICamApiSimulationSceneObject\>\)

Identifier of the object.

```csharp
public static string Id(this ComWrapper<ICamApiSimulationSceneObject> objectCom)
```

#### Parameters

`objectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationSceneObject](CAMAPI.SimulationScene.ICamApiSimulationSceneObject.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_SimulationSceneHelper_Kind_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SimulationScene_ICamApiSimulationSceneObject__"></a> Kind\(ComWrapper<ICamApiSimulationSceneObject\>\)

What the object is.

```csharp
public static TCamApiSimulationSceneObjectKind Kind(this ComWrapper<ICamApiSimulationSceneObject> objectCom)
```

#### Parameters

`objectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationSceneObject](CAMAPI.SimulationScene.ICamApiSimulationSceneObject.md)\>

#### Returns

 [TCamApiSimulationSceneObjectKind](CAMAPI.SimulationScene.TCamApiSimulationSceneObjectKind.md)

### <a id="CAMAPI_DotnetHelper_SimulationSceneHelper_ParentNodeId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SimulationScene_ICamApiSimulationSceneObject__"></a> ParentNodeId\(ComWrapper<ICamApiSimulationSceneObject\>\)

Id of the node whose system holds the vertices; empty for a node itself.

```csharp
public static string ParentNodeId(this ComWrapper<ICamApiSimulationSceneObject> objectCom)
```

#### Parameters

`objectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationSceneObject](CAMAPI.SimulationScene.ICamApiSimulationSceneObject.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_SimulationSceneHelper_ReadChangedObjects_CAMAPI_SimulationScene_ICamApiSimulationSceneFrame_"></a> ReadChangedObjects\(ICamApiSimulationSceneFrame\)

Changed objects of the frame: index in the scene and revision.

```csharp
public static (int Index, int Revision)[] ReadChangedObjects(this ICamApiSimulationSceneFrame frame)
```

#### Parameters

`frame` [ICamApiSimulationSceneFrame](CAMAPI.SimulationScene.ICamApiSimulationSceneFrame.md)

#### Returns

 \([int](https://learn.microsoft.com/dotnet/api/system.int32) [Index](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.int32,system.int32\-.index), [int](https://learn.microsoft.com/dotnet/api/system.int32) [Revision](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.int32,system.int32\-.revision)\)\[\]

### <a id="CAMAPI_DotnetHelper_SimulationSceneHelper_ReadNodeMatrices_CAMAPI_SimulationScene_ICamApiSimulationSceneFrame_"></a> ReadNodeMatrices\(ICamApiSimulationSceneFrame\)

World matrices of the nodes in the frame: 16 doubles per node, row by row for row vectors.

```csharp
public static double[] ReadNodeMatrices(this ICamApiSimulationSceneFrame frame)
```

#### Parameters

`frame` [ICamApiSimulationSceneFrame](CAMAPI.SimulationScene.ICamApiSimulationSceneFrame.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)\[\]

### <a id="CAMAPI_DotnetHelper_SimulationSceneHelper_ReadPoints_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SimulationScene_ICamApiSimulationScenePolyline__System_Int32_"></a> ReadPoints\(ComWrapper<ICamApiSimulationScenePolyline\>, int\)

Points of the polyline from the point first on: X, Y, Z per point, and 1 per rapid move to the point.
A client that keeps the points it has read passes their number as first.

```csharp
public static (float[] Coords, byte[] RapidFlags) ReadPoints(this ComWrapper<ICamApiSimulationScenePolyline> polylineCom, int first = 0)
```

#### Parameters

`polylineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationScenePolyline](CAMAPI.SimulationScene.ICamApiSimulationScenePolyline.md)\>

`first` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 \([float](https://learn.microsoft.com/dotnet/api/system.single)\[\] [Coords](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.single\[\],system.byte\[\]\-.coords), [byte](https://learn.microsoft.com/dotnet/api/system.byte)\[\] [RapidFlags](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.single\[\],system.byte\[\]\-.rapidflags)\)

### <a id="CAMAPI_DotnetHelper_SimulationSceneHelper_ReadTriangles_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SimulationScene_ICamApiSimulationSceneMesh__"></a> ReadTriangles\(ComWrapper<ICamApiSimulationSceneMesh\>\)

Triangles of the mesh: three vertex indices per triangle.

```csharp
public static int[] ReadTriangles(this ComWrapper<ICamApiSimulationSceneMesh> meshCom)
```

#### Parameters

`meshCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationSceneMesh](CAMAPI.SimulationScene.ICamApiSimulationSceneMesh.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)\[\]

### <a id="CAMAPI_DotnetHelper_SimulationSceneHelper_ReadVertices_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SimulationScene_ICamApiSimulationSceneMesh__"></a> ReadVertices\(ComWrapper<ICamApiSimulationSceneMesh\>\)

Vertices of the mesh: X, Y, Z per vertex and the unit normal per vertex, as 32-bit floats.

```csharp
public static (float[] Coords, float[] Normals) ReadVertices(this ComWrapper<ICamApiSimulationSceneMesh> meshCom)
```

#### Parameters

`meshCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationSceneMesh](CAMAPI.SimulationScene.ICamApiSimulationSceneMesh.md)\>

#### Returns

 \([float](https://learn.microsoft.com/dotnet/api/system.single)\[\] [Coords](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.single\[\],system.single\[\]\-.coords), [float](https://learn.microsoft.com/dotnet/api/system.single)\[\] [Normals](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.single\[\],system.single\[\]\-.normals)\)

### <a id="CAMAPI_DotnetHelper_SimulationSceneHelper_RegisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SimulationScene_ICamApiSimulationScene__System_String_CAMAPI_EventHandler_ICamApiEventHandler_System_String___"></a> RegisterHandler\(ComWrapper<ICamApiSimulationScene\>, string, ICamApiEventHandler, params string\[\]\)

Register a handler of the scene events. The handler implements [ICamApiEventHandler](CAMAPI.EventHandler.ICamApiEventHandler.md) and
[ICamApiHandlerSimulationSceneChanged](CAMAPI.SimulationScene.ICamApiHandlerSimulationSceneChanged.md), [ICamApiHandlerSimulationSceneFrame](CAMAPI.SimulationScene.ICamApiHandlerSimulationSceneFrame.md) or
both; events names the events to get ("SimulationScene_Changed", "SimulationScene_Frame"), none for all.
Throws when the scene refuses. Keep the handler alive while it is registered.

```csharp
public static void RegisterHandler(this ComWrapper<ICamApiSimulationScene> sceneCom, string handlerIdent, ICamApiEventHandler handler, params string[] events)
```

#### Parameters

`sceneCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationScene](CAMAPI.SimulationScene.ICamApiSimulationScene.md)\>

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`handler` [ICamApiEventHandler](CAMAPI.EventHandler.ICamApiEventHandler.md)

`events` [string](https://learn.microsoft.com/dotnet/api/system.string)\[\]

### <a id="CAMAPI_DotnetHelper_SimulationSceneHelper_Revision_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SimulationScene_ICamApiSimulationSceneObject__"></a> Revision\(ComWrapper<ICamApiSimulationSceneObject\>\)

Revision of the state the object describes.

```csharp
public static int Revision(this ComWrapper<ICamApiSimulationSceneObject> objectCom)
```

#### Parameters

`objectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationSceneObject](CAMAPI.SimulationScene.ICamApiSimulationSceneObject.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_SimulationSceneHelper_SceneObjectCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SimulationScene_ICamApiSimulationScene__"></a> SceneObjectCount\(ComWrapper<ICamApiSimulationScene\>\)

Number of scene objects.

```csharp
public static int SceneObjectCount(this ComWrapper<ICamApiSimulationScene> sceneCom)
```

#### Parameters

`sceneCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationScene](CAMAPI.SimulationScene.ICamApiSimulationScene.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_SimulationSceneHelper_UnregisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SimulationScene_ICamApiSimulationScene__System_String_"></a> UnregisterHandler\(ComWrapper<ICamApiSimulationScene\>, string\)

Unregister the handler registered with handlerIdent.

```csharp
public static void UnregisterHandler(this ComWrapper<ICamApiSimulationScene> sceneCom, string handlerIdent)
```

#### Parameters

`sceneCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationScene](CAMAPI.SimulationScene.ICamApiSimulationScene.md)\>

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

