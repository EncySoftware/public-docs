# <a id="CAMAPI_DotnetHelper_ViewManagerHelper"></a> Class ViewManagerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md).

```csharp
public static class ViewManagerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ViewManagerHelper](CAMAPI.DotnetHelper.ViewManagerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ViewManagerHelper_AsGeometryObjects_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualObject__"></a> AsGeometryObjects\(ComWrapper<ICamApiVisualObject\>\)

Geometry aspect of this object, or null if it does not draw the geometry model of the project.

```csharp
public static ComWrapper<ICAMAPIGeometryObjectsVO>? AsGeometryObjects(this ComWrapper<ICamApiVisualObject> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryObjectsVO](CAMAPI.GeomModel.ICAMAPIGeometryObjectsVO.md)\>?

### <a id="CAMAPI_DotnetHelper_ViewManagerHelper_EnumerateViewPorts_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewManager__"></a> EnumerateViewPorts\(ComWrapper<ICamApiViewManager\>\)

Enumerate the viewports rendering this manager's scene. Each yielded wrapper
is disposed once enumeration advances, so do NOT wrap the loop variable in a
using; copy out what you need before the next iteration.

```csharp
public static IEnumerable<ComWrapper<ICamApiViewPort>> EnumerateViewPorts(this ComWrapper<ICamApiViewManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>\>

### <a id="CAMAPI_DotnetHelper_ViewManagerHelper_GetViewPort_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewManager__System_Int32_"></a> GetViewPort\(ComWrapper<ICamApiViewManager\>, int\)

The viewport at the given index (0 .. ViewPortCount-1).

```csharp
public static ComWrapper<ICamApiViewPort> GetViewPort(this ComWrapper<ICamApiViewManager> managerCom, int index)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

### <a id="CAMAPI_DotnetHelper_ViewManagerHelper_GetViewPortCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewManager__"></a> GetViewPortCount\(ComWrapper<ICamApiViewManager\>\)

Number of viewports rendering this manager's scene.

```csharp
public static int GetViewPortCount(this ComWrapper<ICamApiViewManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ViewManagerHelper_HighlightedNode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryObjectsVO__"></a> HighlightedNode\(ComWrapper<ICAMAPIGeometryObjectsVO\>\)

Node of the geometry tree highlighted under the mouse; a null wrapper when none is.

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> HighlightedNode(this ComWrapper<ICAMAPIGeometryObjectsVO> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryObjectsVO](CAMAPI.GeomModel.ICAMAPIGeometryObjectsVO.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_ViewManagerHelper_HighlightedObject_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewManager__"></a> HighlightedObject\(ComWrapper<ICamApiViewManager\>\)

The visual object of the scene highlighted under the mouse; a null wrapper when the
mouse is over nothing the application highlights. What it is shows by the aspects it
has: [AsGeometryObjects(ComWrapper\<ICamApiVisualObject\>)](CAMAPI.DotnetHelper.ViewManagerHelper.md#CAMAPI_DotnetHelper_ViewManagerHelper_AsGeometryObjects_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualObject__) is not null for the geometry of the project.

```csharp
public static ComWrapper<ICamApiVisualObject> HighlightedObject(this ComWrapper<ICamApiViewManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>

