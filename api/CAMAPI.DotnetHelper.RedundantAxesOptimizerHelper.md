# <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper"></a> Class RedundantAxesOptimizerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)

```csharp
public static class RedundantAxesOptimizerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[RedundantAxesOptimizerHelper](CAMAPI.DotnetHelper.RedundantAxesOptimizerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_BuildGraph_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__"></a> BuildGraph\(ComWrapper<ICamApiRedundantAxesOptimizer\>\)

Build the graph of the current axis on its map — the Build graph button.

```csharp
public static void BuildGraph(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_BuildMap_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__"></a> BuildMap\(ComWrapper<ICamApiRedundantAxesOptimizer\>\)

Build the map of the current axis — the Build map button. Returns when the map is built.

```csharp
public static void BuildMap(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_GetAxisCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__"></a> GetAxisCount\(ComWrapper<ICamApiRedundantAxesOptimizer\>\)

Number of axes the optimizer works on — the axis tabs of the window.

```csharp
public static int GetAxisCount(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_GetAxisName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__System_Int32_"></a> GetAxisName\(ComWrapper<ICamApiRedundantAxesOptimizer\>, int\)

Name of the axis at the given index, as on its tab. Throws when the index is out of range.

```csharp
public static string GetAxisName(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom, int index)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_GetCheckCollisions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__"></a> GetCheckCollisions\(ComWrapper<ICamApiRedundantAxesOptimizer\>\)

Check machine collisions when building the map — the Collisions check box.

```csharp
public static bool GetCheckCollisions(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_GetCheckJointLinks_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__"></a> GetCheckJointLinks\(ComWrapper<ICamApiRedundantAxesOptimizer\>\)

Calculate restriction zones for the links when building the map — the Joint links check box.

```csharp
public static bool GetCheckJointLinks(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_GetCheckPart_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__"></a> GetCheckPart\(ComWrapper<ICamApiRedundantAxesOptimizer\>\)

Check collisions with the part when building the map.

```csharp
public static bool GetCheckPart(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_GetCheckWorkpiece_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__"></a> GetCheckWorkpiece\(ComWrapper<ICamApiRedundantAxesOptimizer\>\)

Check collisions with the workpiece when building the map.

```csharp
public static bool GetCheckWorkpiece(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_GetCurrentAxis_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__"></a> GetCurrentAxis\(ComWrapper<ICamApiRedundantAxesOptimizer\>\)

Index of the current axis: BuildMap, BuildGraph and the settings are about it.

```csharp
public static int GetCurrentAxis(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_GetGraphPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__System_Int32_"></a> GetGraphPoint\(ComWrapper<ICamApiRedundantAxesOptimizer\>, int\)

Point of the graph: the length along the toolpath, mm, and the axis value there.

```csharp
public static TCamApiRedundantAxesGraphPoint GetGraphPoint(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom, int index)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TCamApiRedundantAxesGraphPoint](CAMAPI.TechOperation.TCamApiRedundantAxesGraphPoint.md)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_GetGraphPointCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__"></a> GetGraphPointCount\(ComWrapper<ICamApiRedundantAxesOptimizer\>\)

Number of points of the graph of the current axis; 0 when it has no graph.

```csharp
public static int GetGraphPointCount(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_GetMapInfo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__"></a> GetMapInfo\(ComWrapper<ICamApiRedundantAxesOptimizer\>\)

Map of the current axis: its rows and the toolpath length. Throws when the axis has no map.

```csharp
public static TCamApiRedundantAxesMapInfo GetMapInfo(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

#### Returns

 [TCamApiRedundantAxesMapInfo](CAMAPI.TechOperation.TCamApiRedundantAxesMapInfo.md)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_GetMapRow_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__System_Int32_"></a> GetMapRow\(ComWrapper<ICamApiRedundantAxesOptimizer\>, int\)

Row of the map: the axis value it starts at and the number of its restricted zones.

```csharp
public static TCamApiRedundantAxesMapRow GetMapRow(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom, int row)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

`row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TCamApiRedundantAxesMapRow](CAMAPI.TechOperation.TCamApiRedundantAxesMapRow.md)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_GetMapZone_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__System_Int32_System_Int32_"></a> GetMapZone\(ComWrapper<ICamApiRedundantAxesOptimizer\>, int, int\)

Restricted zone of the row: why it is restricted and where it starts and ends along the toolpath, mm.

```csharp
public static TCamApiRedundantAxesMapZone GetMapZone(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom, int row, int zone)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

`row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`zone` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TCamApiRedundantAxesMapZone](CAMAPI.TechOperation.TCamApiRedundantAxesMapZone.md)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_GetResolution_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__"></a> GetResolution\(ComWrapper<ICamApiRedundantAxesOptimizer\>\)

Number of divisions of the axis range in the map — the Resolution field.

```csharp
public static int GetResolution(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_GetSafeDistanceX_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__"></a> GetSafeDistanceX\(ComWrapper<ICamApiRedundantAxesOptimizer\>\)

Safe distance of the graph from the restricted zones along the toolpath, mm.

```csharp
public static double GetSafeDistanceX(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_GetSafeDistanceY_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__"></a> GetSafeDistanceY\(ComWrapper<ICamApiRedundantAxesOptimizer\>\)

Safe distance of the graph from the restricted zones along the axis, in axis units.

```csharp
public static double GetSafeDistanceY(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_GetStep_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__"></a> GetStep\(ComWrapper<ICamApiRedundantAxesOptimizer\>\)

Map step along the toolpath, mm — the Step field.

```csharp
public static double GetStep(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_GetStepFromToolDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__"></a> GetStepFromToolDiameter\(ComWrapper<ICamApiRedundantAxesOptimizer\>\)

The map step is the diameter of the operation tool.

```csharp
public static bool GetStepFromToolDiameter(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_HasMap_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__"></a> HasMap\(ComWrapper<ICamApiRedundantAxesOptimizer\>\)

The current axis has a fully built map: built by BuildMap or kept by the operation.

```csharp
public static bool HasMap(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_SelectAxis_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__System_Int32_"></a> SelectAxis\(ComWrapper<ICamApiRedundantAxesOptimizer\>, int\)

Make the axis at the given index current; the settings are reloaded from the operation for it.

```csharp
public static void SelectAxis(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom, int index)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_SetCheckCollisions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__System_Boolean_"></a> SetCheckCollisions\(ComWrapper<ICamApiRedundantAxesOptimizer\>, bool\)

Switch the check of machine collisions when building the map.

```csharp
public static void SetCheckCollisions(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom, bool value)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_SetCheckJointLinks_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__System_Boolean_"></a> SetCheckJointLinks\(ComWrapper<ICamApiRedundantAxesOptimizer\>, bool\)

Switch the restriction zones for the links when building the map.

```csharp
public static void SetCheckJointLinks(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom, bool value)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_SetCheckPart_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__System_Boolean_"></a> SetCheckPart\(ComWrapper<ICamApiRedundantAxesOptimizer\>, bool\)

Switch the check of collisions with the part; works with CheckCollisions only.

```csharp
public static void SetCheckPart(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom, bool value)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_SetCheckWorkpiece_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__System_Boolean_"></a> SetCheckWorkpiece\(ComWrapper<ICamApiRedundantAxesOptimizer\>, bool\)

Switch the check of collisions with the workpiece; works with CheckCollisions only.

```csharp
public static void SetCheckWorkpiece(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom, bool value)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_SetResolution_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__System_Int32_"></a> SetResolution\(ComWrapper<ICamApiRedundantAxesOptimizer\>, int\)

Set the number of divisions of the axis range in the map.

```csharp
public static void SetResolution(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom, int value)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_SetSafeDistanceX_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__System_Double_"></a> SetSafeDistanceX\(ComWrapper<ICamApiRedundantAxesOptimizer\>, double\)

Set the safe distance of the graph from the restricted zones along the toolpath, mm.

```csharp
public static void SetSafeDistanceX(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom, double value)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_SetSafeDistanceY_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__System_Double_"></a> SetSafeDistanceY\(ComWrapper<ICamApiRedundantAxesOptimizer\>, double\)

Set the safe distance of the graph from the restricted zones along the axis, in axis units.

```csharp
public static void SetSafeDistanceY(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom, double value)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_SetStep_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__System_Double_"></a> SetStep\(ComWrapper<ICamApiRedundantAxesOptimizer\>, double\)

Set the map step along the toolpath, mm; turns StepFromToolDiameter off.

```csharp
public static void SetStep(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom, double value)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_SetStepFromToolDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__System_Boolean_"></a> SetStepFromToolDiameter\(ComWrapper<ICamApiRedundantAxesOptimizer\>, bool\)

Take the map step from the diameter of the operation tool.

```csharp
public static void SetStepFromToolDiameter(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom, bool value)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_RedundantAxesOptimizerHelper_UpdateToolpath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer__"></a> UpdateToolpath\(ComWrapper<ICamApiRedundantAxesOptimizer\>\)

Recalculate the operation along the built graph — the Update toolpath button.

```csharp
public static void UpdateToolpath(this ComWrapper<ICamApiRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

