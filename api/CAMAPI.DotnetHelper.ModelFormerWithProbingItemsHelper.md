# <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper"></a> Class ModelFormerWithProbingItemsHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)

```csharp
public static class ModelFormerWithProbingItemsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithProbingItemsHelper](CAMAPI.DotnetHelper.ModelFormerWithProbingItemsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_AddBossCycle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__"></a> AddBossCycle\(ComWrapper<ICamApiModelFormerWithProbingItems\>\)

Add a boss probing cycle to the job assignment. Returns [ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md) directly.

```csharp
public static ComWrapper<ICamApiBossProbingCycle> AddBossCycle(this ComWrapper<ICamApiModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBossProbingCycle](CAMAPI.ModelFormerTypes.ICamApiBossProbingCycle.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_AddCycleByTemplate_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__System_String_"></a> AddCycleByTemplate\(ComWrapper<ICamApiModelFormerWithProbingItems\>, string\)

Creates a probing model item from the given template file name.

```csharp
public static ComWrapper<ICamApiProbingModelItem>? AddCycleByTemplate(this ComWrapper<ICamApiModelFormerWithProbingItems> c, string templateFileName)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

`templateFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingModelItem](CAMAPI.ModelFormerTypes.ICamApiProbingModelItem.md)\>?

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_AddDoubleWallExternalCornerCycle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__"></a> AddDoubleWallExternalCornerCycle\(ComWrapper<ICamApiModelFormerWithProbingItems\>\)

Add a double-wall external corner probing cycle to the job assignment. Returns [ICamApiDoubleWallExternalCornerCycle](CAMAPI.ModelFormerTypes.ICamApiDoubleWallExternalCornerCycle.md) directly.

```csharp
public static ComWrapper<ICamApiDoubleWallExternalCornerCycle> AddDoubleWallExternalCornerCycle(this ComWrapper<ICamApiModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiDoubleWallExternalCornerCycle](CAMAPI.ModelFormerTypes.ICamApiDoubleWallExternalCornerCycle.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_AddDoubleWallInternalCornerCycle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__"></a> AddDoubleWallInternalCornerCycle\(ComWrapper<ICamApiModelFormerWithProbingItems\>\)

Add a double-wall internal corner probing cycle to the job assignment. Returns [ICamApiDoubleWallInternalCornerCycle](CAMAPI.ModelFormerTypes.ICamApiDoubleWallInternalCornerCycle.md) directly.

```csharp
public static ComWrapper<ICamApiDoubleWallInternalCornerCycle> AddDoubleWallInternalCornerCycle(this ComWrapper<ICamApiModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiDoubleWallInternalCornerCycle](CAMAPI.ModelFormerTypes.ICamApiDoubleWallInternalCornerCycle.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_AddExternalRectangleCycle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__"></a> AddExternalRectangleCycle\(ComWrapper<ICamApiModelFormerWithProbingItems\>\)

Add an external rectangle probing cycle to the job assignment. Returns [ICamApiExternalRectangleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiExternalRectangleProbingCycle.md) directly.

```csharp
public static ComWrapper<ICamApiExternalRectangleProbingCycle> AddExternalRectangleCycle(this ComWrapper<ICamApiModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExternalRectangleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiExternalRectangleProbingCycle.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_AddFrameOutputCycle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__"></a> AddFrameOutputCycle\(ComWrapper<ICamApiModelFormerWithProbingItems\>\)

Add a frame output probing cycle to the job assignment. Returns [ICamApiFrameOutputProbingCycle](CAMAPI.ModelFormerTypes.ICamApiFrameOutputProbingCycle.md) directly.

```csharp
public static ComWrapper<ICamApiFrameOutputProbingCycle> AddFrameOutputCycle(this ComWrapper<ICamApiModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFrameOutputProbingCycle](CAMAPI.ModelFormerTypes.ICamApiFrameOutputProbingCycle.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_AddGrooveCycle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__"></a> AddGrooveCycle\(ComWrapper<ICamApiModelFormerWithProbingItems\>\)

Add a groove probing cycle to the job assignment. Returns [ICamApiGrooveProbingCycle](CAMAPI.ModelFormerTypes.ICamApiGrooveProbingCycle.md) directly.

```csharp
public static ComWrapper<ICamApiGrooveProbingCycle> AddGrooveCycle(this ComWrapper<ICamApiModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGrooveProbingCycle](CAMAPI.ModelFormerTypes.ICamApiGrooveProbingCycle.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_AddGrooveProtectedCycle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__"></a> AddGrooveProtectedCycle\(ComWrapper<ICamApiModelFormerWithProbingItems\>\)

Add a groove probing protected cycle to the job assignment. Returns [ICamApiGrooveProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiGrooveProbingProtectedCycle.md) directly.

```csharp
public static ComWrapper<ICamApiGrooveProbingProtectedCycle> AddGrooveProtectedCycle(this ComWrapper<ICamApiModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGrooveProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiGrooveProbingProtectedCycle.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_AddGroup_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__"></a> AddGroup\(ComWrapper<ICamApiModelFormerWithProbingItems\>\)

Add a group item to the probing job assignment.
Equivalent to clicking the "Group" button in the UI.

```csharp
public static ComWrapper<ICamApiProbingModelItem> AddGroup(this ComWrapper<ICamApiModelFormerWithProbingItems> modelFormerCom)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingModelItem](CAMAPI.ModelFormerTypes.ICamApiProbingModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_AddHoleCycle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__"></a> AddHoleCycle\(ComWrapper<ICamApiModelFormerWithProbingItems\>\)

Add a hole probing cycle to the job assignment. Returns [ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md) directly.

```csharp
public static ComWrapper<ICamApiHoleProbingCycle> AddHoleCycle(this ComWrapper<ICamApiModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingCycle.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_AddHoleProtectedCycle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__"></a> AddHoleProtectedCycle\(ComWrapper<ICamApiModelFormerWithProbingItems\>\)

Add a hole probing protected cycle to the job assignment. Returns [ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md) directly.

```csharp
public static ComWrapper<ICamApiHoleProbingProtectedCycle> AddHoleProtectedCycle(this ComWrapper<ICamApiModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiHoleProbingProtectedCycle.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_AddInternalRectangleCycle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__"></a> AddInternalRectangleCycle\(ComWrapper<ICamApiModelFormerWithProbingItems\>\)

Add an internal rectangle probing cycle to the job assignment. Returns [ICamApiInternalRectangleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiInternalRectangleProbingCycle.md) directly.

```csharp
public static ComWrapper<ICamApiInternalRectangleProbingCycle> AddInternalRectangleCycle(this ComWrapper<ICamApiModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInternalRectangleProbingCycle](CAMAPI.ModelFormerTypes.ICamApiInternalRectangleProbingCycle.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_AddInternalRectangleProtectedCycle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__"></a> AddInternalRectangleProtectedCycle\(ComWrapper<ICamApiModelFormerWithProbingItems\>\)

Add an internal rectangle probing protected cycle to the job assignment. Returns [ICamApiInternalRectangleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiInternalRectangleProbingProtectedCycle.md) directly.

```csharp
public static ComWrapper<ICamApiInternalRectangleProbingProtectedCycle> AddInternalRectangleProtectedCycle(this ComWrapper<ICamApiModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInternalRectangleProbingProtectedCycle](CAMAPI.ModelFormerTypes.ICamApiInternalRectangleProbingProtectedCycle.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_AddMovement_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__"></a> AddMovement\(ComWrapper<ICamApiModelFormerWithProbingItems\>\)

Add a movement item to the probing job assignment.
Equivalent to clicking the "Movement" button in the UI.

```csharp
public static ComWrapper<ICamApiProbingModelItem> AddMovement(this ComWrapper<ICamApiModelFormerWithProbingItems> modelFormerCom)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingModelItem](CAMAPI.ModelFormerTypes.ICamApiProbingModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_AddNcActionItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__"></a> AddNcActionItem\(ComWrapper<ICamApiModelFormerWithProbingItems\>\)

Add an NC action probing item to the job assignment. Returns [ICamApiNcActionProbingCycle](CAMAPI.ModelFormerTypes.ICamApiNcActionProbingCycle.md) directly.

```csharp
public static ComWrapper<ICamApiNcActionProbingCycle> AddNcActionItem(this ComWrapper<ICamApiModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNcActionProbingCycle](CAMAPI.ModelFormerTypes.ICamApiNcActionProbingCycle.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_AddSurfaceCycle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__"></a> AddSurfaceCycle\(ComWrapper<ICamApiModelFormerWithProbingItems\>\)

Add a surface probing cycle to the job assignment. Returns [ICamApiSurfaceProbingCycle](CAMAPI.ModelFormerTypes.ICamApiSurfaceProbingCycle.md) directly.

```csharp
public static ComWrapper<ICamApiSurfaceProbingCycle> AddSurfaceCycle(this ComWrapper<ICamApiModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSurfaceProbingCycle](CAMAPI.ModelFormerTypes.ICamApiSurfaceProbingCycle.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_AddThreePointsWebCycle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__"></a> AddThreePointsWebCycle\(ComWrapper<ICamApiModelFormerWithProbingItems\>\)

Add a three-points web probing cycle to the job assignment. Returns [ICamApiThreePointsWebProbingCycle](CAMAPI.ModelFormerTypes.ICamApiThreePointsWebProbingCycle.md) directly.

```csharp
public static ComWrapper<ICamApiThreePointsWebProbingCycle> AddThreePointsWebCycle(this ComWrapper<ICamApiModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThreePointsWebProbingCycle](CAMAPI.ModelFormerTypes.ICamApiThreePointsWebProbingCycle.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_AddTripleWallExternalCornerCycle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__"></a> AddTripleWallExternalCornerCycle\(ComWrapper<ICamApiModelFormerWithProbingItems\>\)

Add a triple-wall external corner probing cycle to the job assignment. Returns [ICamApiTripleWallExternalCornerCycle](CAMAPI.ModelFormerTypes.ICamApiTripleWallExternalCornerCycle.md) directly.

```csharp
public static ComWrapper<ICamApiTripleWallExternalCornerCycle> AddTripleWallExternalCornerCycle(this ComWrapper<ICamApiModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTripleWallExternalCornerCycle](CAMAPI.ModelFormerTypes.ICamApiTripleWallExternalCornerCycle.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_AddTripleWallInternalCornerCycle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__"></a> AddTripleWallInternalCornerCycle\(ComWrapper<ICamApiModelFormerWithProbingItems\>\)

Add a triple-wall internal corner probing cycle to the job assignment. Returns [ICamApiTripleWallInternalCornerCycle](CAMAPI.ModelFormerTypes.ICamApiTripleWallInternalCornerCycle.md) directly.

```csharp
public static ComWrapper<ICamApiTripleWallInternalCornerCycle> AddTripleWallInternalCornerCycle(this ComWrapper<ICamApiModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTripleWallInternalCornerCycle](CAMAPI.ModelFormerTypes.ICamApiTripleWallInternalCornerCycle.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_AddWebCycle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__"></a> AddWebCycle\(ComWrapper<ICamApiModelFormerWithProbingItems\>\)

Add a web probing cycle to the job assignment. Returns [ICamApiWebProbingCycle](CAMAPI.ModelFormerTypes.ICamApiWebProbingCycle.md) directly.

```csharp
public static ComWrapper<ICamApiWebProbingCycle> AddWebCycle(this ComWrapper<ICamApiModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWebProbingCycle](CAMAPI.ModelFormerTypes.ICamApiWebProbingCycle.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__"></a> Clear\(ComWrapper<ICamApiModelFormerWithProbingItems\>\)

Removes all items from the probing job assignment tree.

```csharp
public static void Clear(this ComWrapper<ICamApiModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_DeleteItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingModelItem__"></a> DeleteItem\(ComWrapper<ICamApiModelFormerWithProbingItems\>, ComWrapper<ICamApiProbingModelItem\>\)

Deletes the given item from the probing job assignment tree.

```csharp
public static void DeleteItem(this ComWrapper<ICamApiModelFormerWithProbingItems> c, ComWrapper<ICamApiProbingModelItem> item)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

`item` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingModelItem](CAMAPI.ModelFormerTypes.ICamApiProbingModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_EnumerateProbingItems_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__"></a> EnumerateProbingItems\(ComWrapper<ICamApiModelFormerWithProbingItems\>\)

Enumerates all probing model items (depth-first).

```csharp
public static IEnumerable<ComWrapper<ICamApiProbingModelItem>> EnumerateProbingItems(this ComWrapper<ICamApiModelFormerWithProbingItems> modelFormerCom)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingModelItem](CAMAPI.ModelFormerTypes.ICamApiProbingModelItem.md)\>\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_GetSelectedItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__"></a> GetSelectedItem\(ComWrapper<ICamApiModelFormerWithProbingItems\>\)

Returns the currently selected item in the job assignment tree, or null if nothing is selected.

```csharp
public static ComWrapper<ICamApiProbingModelItem>? GetSelectedItem(this ComWrapper<ICamApiModelFormerWithProbingItems> modelFormerCom)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingModelItem](CAMAPI.ModelFormerTypes.ICamApiProbingModelItem.md)\>?

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_GetTemplateLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__System_Int32_"></a> GetTemplateLibrary\(ComWrapper<ICamApiModelFormerWithProbingItems\>, int\)

Returns the template library at the given zero-based index, or null if out of range.

```csharp
public static ComWrapper<ICamApiProbingTemplateLibrary>? GetTemplateLibrary(this ComWrapper<ICamApiModelFormerWithProbingItems> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingTemplateLibrary](CAMAPI.ModelFormerTypes.ICamApiProbingTemplateLibrary.md)\>?

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProbingItemsHelper_GetTemplateLibraryCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProbingItems__"></a> GetTemplateLibraryCount\(ComWrapper<ICamApiModelFormerWithProbingItems\>\)

Returns the number of loaded probing template libraries.

```csharp
public static int GetTemplateLibraryCount(this ComWrapper<ICamApiModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProbingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProbingItems.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

