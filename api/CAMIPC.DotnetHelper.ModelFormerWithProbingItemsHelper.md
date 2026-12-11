# <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper"></a> Class ModelFormerWithProbingItemsHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)

```csharp
public static class ModelFormerWithProbingItemsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithProbingItemsHelper](CAMIPC.DotnetHelper.ModelFormerWithProbingItemsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_AddBossCycle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__"></a> AddBossCycle\(ComWrapper<ICamIpcModelFormerWithProbingItems\>\)

Add a boss probing cycle to the job assignment.

```csharp
public static ComWrapper<ICamIpcBossProbingCycle> AddBossCycle(this ComWrapper<ICamIpcModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBossProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcBossProbingCycle.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_AddCycleByTemplate_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__System_String_"></a> AddCycleByTemplate\(ComWrapper<ICamIpcModelFormerWithProbingItems\>, string\)

Creates a probing model item from the given template file name.

```csharp
public static ComWrapper<ICamIpcProbingModelItem>? AddCycleByTemplate(this ComWrapper<ICamIpcModelFormerWithProbingItems> c, string templateFileName)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

`templateFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingModelItem](CAMIPC.ModelFormerTypes.ICamIpcProbingModelItem.md)\>?

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_AddDoubleWallExternalCornerCycle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__"></a> AddDoubleWallExternalCornerCycle\(ComWrapper<ICamIpcModelFormerWithProbingItems\>\)

Add a double-wall external corner probing cycle to the job assignment.

```csharp
public static ComWrapper<ICamIpcDoubleWallExternalCornerCycle> AddDoubleWallExternalCornerCycle(this ComWrapper<ICamIpcModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcDoubleWallExternalCornerCycle](CAMIPC.ModelFormerTypes.ICamIpcDoubleWallExternalCornerCycle.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_AddDoubleWallInternalCornerCycle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__"></a> AddDoubleWallInternalCornerCycle\(ComWrapper<ICamIpcModelFormerWithProbingItems\>\)

Add a double-wall internal corner probing cycle to the job assignment.

```csharp
public static ComWrapper<ICamIpcDoubleWallInternalCornerCycle> AddDoubleWallInternalCornerCycle(this ComWrapper<ICamIpcModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcDoubleWallInternalCornerCycle](CAMIPC.ModelFormerTypes.ICamIpcDoubleWallInternalCornerCycle.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_AddExternalRectangleCycle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__"></a> AddExternalRectangleCycle\(ComWrapper<ICamIpcModelFormerWithProbingItems\>\)

Add an external rectangle probing cycle to the job assignment.

```csharp
public static ComWrapper<ICamIpcExternalRectangleProbingCycle> AddExternalRectangleCycle(this ComWrapper<ICamIpcModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExternalRectangleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcExternalRectangleProbingCycle.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_AddFrameOutputCycle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__"></a> AddFrameOutputCycle\(ComWrapper<ICamIpcModelFormerWithProbingItems\>\)

Add a frame output probing cycle to the job assignment.

```csharp
public static ComWrapper<ICamIpcFrameOutputProbingCycle> AddFrameOutputCycle(this ComWrapper<ICamIpcModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFrameOutputProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcFrameOutputProbingCycle.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_AddGrooveCycle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__"></a> AddGrooveCycle\(ComWrapper<ICamIpcModelFormerWithProbingItems\>\)

Add a groove probing cycle to the job assignment.

```csharp
public static ComWrapper<ICamIpcGrooveProbingCycle> AddGrooveCycle(this ComWrapper<ICamIpcModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGrooveProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcGrooveProbingCycle.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_AddGrooveProtectedCycle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__"></a> AddGrooveProtectedCycle\(ComWrapper<ICamIpcModelFormerWithProbingItems\>\)

Add a groove probing protected cycle to the job assignment.

```csharp
public static ComWrapper<ICamIpcGrooveProbingProtectedCycle> AddGrooveProtectedCycle(this ComWrapper<ICamIpcModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGrooveProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcGrooveProbingProtectedCycle.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_AddGroup_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__"></a> AddGroup\(ComWrapper<ICamIpcModelFormerWithProbingItems\>\)

Add a group item to the probing job assignment.
Equivalent to clicking the "Group" button in the UI.

```csharp
public static ComWrapper<ICamIpcProbingModelItem> AddGroup(this ComWrapper<ICamIpcModelFormerWithProbingItems> modelFormerCom)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingModelItem](CAMIPC.ModelFormerTypes.ICamIpcProbingModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_AddHoleCycle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__"></a> AddHoleCycle\(ComWrapper<ICamIpcModelFormerWithProbingItems\>\)

Add a hole probing cycle to the job assignment.

```csharp
public static ComWrapper<ICamIpcHoleProbingCycle> AddHoleCycle(this ComWrapper<ICamIpcModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingCycle.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_AddHoleProtectedCycle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__"></a> AddHoleProtectedCycle\(ComWrapper<ICamIpcModelFormerWithProbingItems\>\)

Add a hole probing protected cycle to the job assignment.

```csharp
public static ComWrapper<ICamIpcHoleProbingProtectedCycle> AddHoleProtectedCycle(this ComWrapper<ICamIpcModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcHoleProbingProtectedCycle.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_AddInternalRectangleCycle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__"></a> AddInternalRectangleCycle\(ComWrapper<ICamIpcModelFormerWithProbingItems\>\)

Add an internal rectangle probing cycle to the job assignment.

```csharp
public static ComWrapper<ICamIpcInternalRectangleProbingCycle> AddInternalRectangleCycle(this ComWrapper<ICamIpcModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcInternalRectangleProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcInternalRectangleProbingCycle.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_AddInternalRectangleProtectedCycle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__"></a> AddInternalRectangleProtectedCycle\(ComWrapper<ICamIpcModelFormerWithProbingItems\>\)

Add an internal rectangle probing protected cycle to the job assignment.

```csharp
public static ComWrapper<ICamIpcInternalRectangleProbingProtectedCycle> AddInternalRectangleProtectedCycle(this ComWrapper<ICamIpcModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcInternalRectangleProbingProtectedCycle](CAMIPC.ModelFormerTypes.ICamIpcInternalRectangleProbingProtectedCycle.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_AddMovement_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__"></a> AddMovement\(ComWrapper<ICamIpcModelFormerWithProbingItems\>\)

Add a movement item to the probing job assignment.
Equivalent to clicking the "Movement" button in the UI.

```csharp
public static ComWrapper<ICamIpcProbingModelItem> AddMovement(this ComWrapper<ICamIpcModelFormerWithProbingItems> modelFormerCom)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingModelItem](CAMIPC.ModelFormerTypes.ICamIpcProbingModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_AddNcActionItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__"></a> AddNcActionItem\(ComWrapper<ICamIpcModelFormerWithProbingItems\>\)

Add an NC action probing item to the job assignment.

```csharp
public static ComWrapper<ICamIpcNcActionProbingCycle> AddNcActionItem(this ComWrapper<ICamIpcModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNcActionProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcNcActionProbingCycle.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_AddSurfaceCycle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__"></a> AddSurfaceCycle\(ComWrapper<ICamIpcModelFormerWithProbingItems\>\)

Add a surface probing cycle to the job assignment.

```csharp
public static ComWrapper<ICamIpcSurfaceProbingCycle> AddSurfaceCycle(this ComWrapper<ICamIpcModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSurfaceProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcSurfaceProbingCycle.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_AddThreePointsWebCycle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__"></a> AddThreePointsWebCycle\(ComWrapper<ICamIpcModelFormerWithProbingItems\>\)

Add a three-points web probing cycle to the job assignment.

```csharp
public static ComWrapper<ICamIpcThreePointsWebProbingCycle> AddThreePointsWebCycle(this ComWrapper<ICamIpcModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThreePointsWebProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcThreePointsWebProbingCycle.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_AddTripleWallExternalCornerCycle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__"></a> AddTripleWallExternalCornerCycle\(ComWrapper<ICamIpcModelFormerWithProbingItems\>\)

Add a triple-wall external corner probing cycle to the job assignment.

```csharp
public static ComWrapper<ICamIpcTripleWallExternalCornerCycle> AddTripleWallExternalCornerCycle(this ComWrapper<ICamIpcModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTripleWallExternalCornerCycle](CAMIPC.ModelFormerTypes.ICamIpcTripleWallExternalCornerCycle.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_AddTripleWallInternalCornerCycle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__"></a> AddTripleWallInternalCornerCycle\(ComWrapper<ICamIpcModelFormerWithProbingItems\>\)

Add a triple-wall internal corner probing cycle to the job assignment.

```csharp
public static ComWrapper<ICamIpcTripleWallInternalCornerCycle> AddTripleWallInternalCornerCycle(this ComWrapper<ICamIpcModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTripleWallInternalCornerCycle](CAMIPC.ModelFormerTypes.ICamIpcTripleWallInternalCornerCycle.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_AddWebCycle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__"></a> AddWebCycle\(ComWrapper<ICamIpcModelFormerWithProbingItems\>\)

Add a web probing cycle to the job assignment.

```csharp
public static ComWrapper<ICamIpcWebProbingCycle> AddWebCycle(this ComWrapper<ICamIpcModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcWebProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcWebProbingCycle.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__"></a> Clear\(ComWrapper<ICamIpcModelFormerWithProbingItems\>\)

Removes all items from the probing job assignment tree.

```csharp
public static void Clear(this ComWrapper<ICamIpcModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_DeleteItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingModelItem__"></a> DeleteItem\(ComWrapper<ICamIpcModelFormerWithProbingItems\>, ComWrapper<ICamIpcProbingModelItem\>\)

Deletes the given item from the probing job assignment tree.

```csharp
public static void DeleteItem(this ComWrapper<ICamIpcModelFormerWithProbingItems> c, ComWrapper<ICamIpcProbingModelItem> item)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

`item` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingModelItem](CAMIPC.ModelFormerTypes.ICamIpcProbingModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_EnumerateProbingItems_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__"></a> EnumerateProbingItems\(ComWrapper<ICamIpcModelFormerWithProbingItems\>\)

Enumerates all probing model items (depth-first).

```csharp
public static IEnumerable<ComWrapper<ICamIpcProbingModelItem>> EnumerateProbingItems(this ComWrapper<ICamIpcModelFormerWithProbingItems> modelFormerCom)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingModelItem](CAMIPC.ModelFormerTypes.ICamIpcProbingModelItem.md)\>\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_GetSelectedItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__"></a> GetSelectedItem\(ComWrapper<ICamIpcModelFormerWithProbingItems\>\)

Returns the currently selected item in the job assignment tree, or null if nothing is selected.

```csharp
public static ComWrapper<ICamIpcProbingModelItem>? GetSelectedItem(this ComWrapper<ICamIpcModelFormerWithProbingItems> modelFormerCom)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingModelItem](CAMIPC.ModelFormerTypes.ICamIpcProbingModelItem.md)\>?

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_GetTemplateLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__System_Int32_"></a> GetTemplateLibrary\(ComWrapper<ICamIpcModelFormerWithProbingItems\>, int\)

Returns the template library at the given zero-based index, or null if out of range.

```csharp
public static ComWrapper<ICamIpcProbingTemplateLibrary>? GetTemplateLibrary(this ComWrapper<ICamIpcModelFormerWithProbingItems> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingTemplateLibrary](CAMIPC.ModelFormerTypes.ICamIpcProbingTemplateLibrary.md)\>?

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProbingItemsHelper_GetTemplateLibraryCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProbingItems__"></a> GetTemplateLibraryCount\(ComWrapper<ICamIpcModelFormerWithProbingItems\>\)

Returns the number of loaded probing template libraries.

```csharp
public static int GetTemplateLibraryCount(this ComWrapper<ICamIpcModelFormerWithProbingItems> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProbingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProbingItems.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

