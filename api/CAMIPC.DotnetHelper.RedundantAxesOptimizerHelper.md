# <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper"></a> Class RedundantAxesOptimizerHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)

```csharp
public static class RedundantAxesOptimizerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[RedundantAxesOptimizerHelper](CAMIPC.DotnetHelper.RedundantAxesOptimizerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_BuildGraph_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__"></a> BuildGraph\(ComWrapper<ICamIpcRedundantAxesOptimizer\>\)

Build the graph of the current axis on its map — the Build graph button.

```csharp
public static void BuildGraph(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_BuildMap_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__"></a> BuildMap\(ComWrapper<ICamIpcRedundantAxesOptimizer\>\)

Build the map of the current axis — the Build map button. Returns when the map is built.

```csharp
public static void BuildMap(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_GetAxisCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__"></a> GetAxisCount\(ComWrapper<ICamIpcRedundantAxesOptimizer\>\)

Number of axes the optimizer works on — the axis tabs of the window.

```csharp
public static int GetAxisCount(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_GetAxisName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__System_Int32_"></a> GetAxisName\(ComWrapper<ICamIpcRedundantAxesOptimizer\>, int\)

Name of the axis at the given index, as on its tab. Throws when the index is out of range.

```csharp
public static string GetAxisName(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom, int index)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_GetCheckCollisions_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__"></a> GetCheckCollisions\(ComWrapper<ICamIpcRedundantAxesOptimizer\>\)

Check machine collisions when building the map — the Collisions check box.

```csharp
public static bool GetCheckCollisions(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_GetCheckJointLinks_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__"></a> GetCheckJointLinks\(ComWrapper<ICamIpcRedundantAxesOptimizer\>\)

Calculate restriction zones for the links when building the map — the Joint links check box.

```csharp
public static bool GetCheckJointLinks(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_GetCheckPart_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__"></a> GetCheckPart\(ComWrapper<ICamIpcRedundantAxesOptimizer\>\)

Check collisions with the part when building the map.

```csharp
public static bool GetCheckPart(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_GetCheckWorkpiece_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__"></a> GetCheckWorkpiece\(ComWrapper<ICamIpcRedundantAxesOptimizer\>\)

Check collisions with the workpiece when building the map.

```csharp
public static bool GetCheckWorkpiece(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_GetCurrentAxis_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__"></a> GetCurrentAxis\(ComWrapper<ICamIpcRedundantAxesOptimizer\>\)

Index of the current axis: BuildMap, BuildGraph and the settings are about it.

```csharp
public static int GetCurrentAxis(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_GetGraphPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__System_Int32_"></a> GetGraphPoint\(ComWrapper<ICamIpcRedundantAxesOptimizer\>, int\)

Point of the graph: the length along the toolpath, mm, and the axis value there.

```csharp
public static TCamApiRedundantAxesGraphPoint GetGraphPoint(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom, int index)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TCamApiRedundantAxesGraphPoint](CAMAPI.TechOperation.TCamApiRedundantAxesGraphPoint.md)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_GetGraphPointCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__"></a> GetGraphPointCount\(ComWrapper<ICamIpcRedundantAxesOptimizer\>\)

Number of points of the graph of the current axis; 0 when it has no graph.

```csharp
public static int GetGraphPointCount(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_GetMapInfo_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__"></a> GetMapInfo\(ComWrapper<ICamIpcRedundantAxesOptimizer\>\)

Map of the current axis: its rows and the toolpath length. Throws when the axis has no map.

```csharp
public static TCamApiRedundantAxesMapInfo GetMapInfo(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

#### Returns

 [TCamApiRedundantAxesMapInfo](CAMAPI.TechOperation.TCamApiRedundantAxesMapInfo.md)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_GetMapRow_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__System_Int32_"></a> GetMapRow\(ComWrapper<ICamIpcRedundantAxesOptimizer\>, int\)

Row of the map: the axis value it starts at and the number of its restricted zones. The zones come with it in
one request, so GetMapZone of this row does not go to CAM.

```csharp
public static TCamApiRedundantAxesMapRow GetMapRow(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom, int row)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

`row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TCamApiRedundantAxesMapRow](CAMAPI.TechOperation.TCamApiRedundantAxesMapRow.md)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_GetMapZone_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__System_Int32_System_Int32_"></a> GetMapZone\(ComWrapper<ICamIpcRedundantAxesOptimizer\>, int, int\)

Restricted zone of the row: why it is restricted and where it starts and ends along the toolpath, mm.

```csharp
public static TCamApiRedundantAxesMapZone GetMapZone(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom, int row, int zone)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

`row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`zone` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TCamApiRedundantAxesMapZone](CAMAPI.TechOperation.TCamApiRedundantAxesMapZone.md)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_GetResolution_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__"></a> GetResolution\(ComWrapper<ICamIpcRedundantAxesOptimizer\>\)

Number of divisions of the axis range in the map — the Resolution field.

```csharp
public static int GetResolution(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_GetSafeDistanceX_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__"></a> GetSafeDistanceX\(ComWrapper<ICamIpcRedundantAxesOptimizer\>\)

Safe distance of the graph from the restricted zones along the toolpath, mm.

```csharp
public static double GetSafeDistanceX(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_GetSafeDistanceY_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__"></a> GetSafeDistanceY\(ComWrapper<ICamIpcRedundantAxesOptimizer\>\)

Safe distance of the graph from the restricted zones along the axis, in axis units.

```csharp
public static double GetSafeDistanceY(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_GetStep_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__"></a> GetStep\(ComWrapper<ICamIpcRedundantAxesOptimizer\>\)

Map step along the toolpath, mm — the Step field.

```csharp
public static double GetStep(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_GetStepFromToolDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__"></a> GetStepFromToolDiameter\(ComWrapper<ICamIpcRedundantAxesOptimizer\>\)

The map step is the diameter of the operation tool.

```csharp
public static bool GetStepFromToolDiameter(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_HasMap_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__"></a> HasMap\(ComWrapper<ICamIpcRedundantAxesOptimizer\>\)

The current axis has a fully built map: built by BuildMap or kept by the operation.

```csharp
public static bool HasMap(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_SelectAxis_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__System_Int32_"></a> SelectAxis\(ComWrapper<ICamIpcRedundantAxesOptimizer\>, int\)

Make the axis at the given index current; the settings are reloaded from the operation for it.

```csharp
public static void SelectAxis(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom, int index)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_SetCheckCollisions_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__System_Boolean_"></a> SetCheckCollisions\(ComWrapper<ICamIpcRedundantAxesOptimizer\>, bool\)

Switch the check of machine collisions when building the map.

```csharp
public static void SetCheckCollisions(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom, bool value)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_SetCheckJointLinks_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__System_Boolean_"></a> SetCheckJointLinks\(ComWrapper<ICamIpcRedundantAxesOptimizer\>, bool\)

Switch the restriction zones for the links when building the map.

```csharp
public static void SetCheckJointLinks(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom, bool value)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_SetCheckPart_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__System_Boolean_"></a> SetCheckPart\(ComWrapper<ICamIpcRedundantAxesOptimizer\>, bool\)

Switch the check of collisions with the part; works with CheckCollisions only.

```csharp
public static void SetCheckPart(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom, bool value)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_SetCheckWorkpiece_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__System_Boolean_"></a> SetCheckWorkpiece\(ComWrapper<ICamIpcRedundantAxesOptimizer\>, bool\)

Switch the check of collisions with the workpiece; works with CheckCollisions only.

```csharp
public static void SetCheckWorkpiece(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom, bool value)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_SetResolution_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__System_Int32_"></a> SetResolution\(ComWrapper<ICamIpcRedundantAxesOptimizer\>, int\)

Set the number of divisions of the axis range in the map.

```csharp
public static void SetResolution(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom, int value)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_SetSafeDistanceX_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__System_Double_"></a> SetSafeDistanceX\(ComWrapper<ICamIpcRedundantAxesOptimizer\>, double\)

Set the safe distance of the graph from the restricted zones along the toolpath, mm.

```csharp
public static void SetSafeDistanceX(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom, double value)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_SetSafeDistanceY_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__System_Double_"></a> SetSafeDistanceY\(ComWrapper<ICamIpcRedundantAxesOptimizer\>, double\)

Set the safe distance of the graph from the restricted zones along the axis, in axis units.

```csharp
public static void SetSafeDistanceY(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom, double value)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_SetStep_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__System_Double_"></a> SetStep\(ComWrapper<ICamIpcRedundantAxesOptimizer\>, double\)

Set the map step along the toolpath, mm; turns StepFromToolDiameter off.

```csharp
public static void SetStep(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom, double value)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_SetStepFromToolDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__System_Boolean_"></a> SetStepFromToolDiameter\(ComWrapper<ICamIpcRedundantAxesOptimizer\>, bool\)

Take the map step from the diameter of the operation tool.

```csharp
public static void SetStepFromToolDiameter(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom, bool value)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_RedundantAxesOptimizerHelper_UpdateToolpath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer__"></a> UpdateToolpath\(ComWrapper<ICamIpcRedundantAxesOptimizer\>\)

Recalculate the operation along the built graph — the Update toolpath button.

```csharp
public static void UpdateToolpath(this ComWrapper<ICamIpcRedundantAxesOptimizer> optimizerCom)
```

#### Parameters

`optimizerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

