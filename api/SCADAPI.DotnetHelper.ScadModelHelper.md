# <a id="SCADAPI_DotnetHelper_ScadModelHelper"></a> Class ScadModelHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

In-process SCAD editing. Call synchronously on the application main thread.
Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md). Reacquire objects after project reload.

```csharp
public static class ScadModelHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadModelHelper](SCADAPI.DotnetHelper.ScadModelHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_AcceptExport_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__"></a> AcceptExport\(ComWrapper<IScadApiModel\>\)

```csharp
public static void AcceptExport(this ComWrapper<IScadApiModel> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_AddLayer_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_String_"></a> AddLayer\(ComWrapper<IScadApiModel\>, string\)

Create a runtime layer. The table is not persisted yet.

```csharp
public static TScadApiLayerInfo AddLayer(this ComWrapper<IScadApiModel> source, string name)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [TScadApiLayerInfo](SCADAPI.Model.TScadApiLayerInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_AddPlane_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_String_STTypes_TST3DMatrix_"></a> AddPlane\(ComWrapper<IScadApiModel\>, string, TST3DMatrix\)

```csharp
public static ComWrapper<IScadApiPlane> AddPlane(this ComWrapper<IScadApiModel> source, string name, TST3DMatrix matrix)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_AddSpaceCurve_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurveChain__"></a> AddSpaceCurve\(ComWrapper<IScadApiModel\>, ComWrapper<IScadApiSpaceCurveChain\>\)

Create from this model's buffer. Success clears it; failure retains it.

```csharp
public static ComWrapper<IScadApiSpaceCurve> AddSpaceCurve(this ComWrapper<IScadApiModel> source, ComWrapper<IScadApiSpaceCurveChain> chain)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`chain` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveChain](SCADAPI.Model.IScadApiSpaceCurveChain.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurve](SCADAPI.Model.IScadApiSpaceCurve.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_AddSpaceCurveSegment_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurveSegment__"></a> AddSpaceCurveSegment\(ComWrapper<IScadApiModel\>, ComWrapper<IScadApiSpaceCurveSegment\>\)

Create from this model's buffer. Success clears it; failure retains it.

```csharp
public static ComWrapper<IScadApiSpaceCurve> AddSpaceCurveSegment(this ComWrapper<IScadApiModel> source, ComWrapper<IScadApiSpaceCurveSegment> segment)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`segment` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveSegment](SCADAPI.Model.IScadApiSpaceCurveSegment.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurve](SCADAPI.Model.IScadApiSpaceCurve.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_AnalyzeDrawing_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_"></a> AnalyzeDrawing\(ComWrapper<IScadApiModel\>, long\)

The drawing analysis of a plane, as the Analyze drawing button with nothing selected; the features come
            into the CAM feature store at once. The number of the features found.

```csharp
public static int AnalyzeDrawing(this ComWrapper<IScadApiModel> model, long planeId)
```

#### Parameters

`model` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_CopyPlane_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_System_String_"></a> CopyPlane\(ComWrapper<IScadApiModel\>, long, string\)

Copy a plane within this drawing with new IDs and no Undo.

```csharp
public static ComWrapper<IScadApiPlane> CopyPlane(this ComWrapper<IScadApiModel> source, long planeId, string name)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_CreateSpaceCurveChain_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_String_System_Double_"></a> CreateSpaceCurveChain\(ComWrapper<IScadApiModel\>, string, double\)

Create a detached ordered spatial-curve chain.

```csharp
public static ComWrapper<IScadApiSpaceCurveChain> CreateSpaceCurveChain(this ComWrapper<IScadApiModel> source, string name, double tolerance)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveChain](SCADAPI.Model.IScadApiSpaceCurveChain.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_CreateSpaceCurveSegment_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_String_"></a> CreateSpaceCurveSegment\(ComWrapper<IScadApiModel\>, string\)

Create a detached spatial segment builder.

```csharp
public static ComWrapper<IScadApiSpaceCurveSegment> CreateSpaceCurveSegment(this ComWrapper<IScadApiModel> source, string name)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveSegment](SCADAPI.Model.IScadApiSpaceCurveSegment.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_CreateSpaceCurveSpan_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_String_System_Int64_System_Double_System_Double_System_Boolean_System_Boolean_"></a> CreateSpaceCurveSpan\(ComWrapper<IScadApiModel\>, string, long, double, double, bool, bool\)

Create one associative span of an existing spatial curve.

```csharp
public static ComWrapper<IScadApiSpaceCurve> CreateSpaceCurveSpan(this ComWrapper<IScadApiModel> source, string name, long sourceId, double startLengthFraction, double endLengthFraction, bool startAtKnot, bool endAtKnot)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`sourceId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`startLengthFraction` [double](https://learn.microsoft.com/dotnet/api/system.double)

`endLengthFraction` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAtKnot` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`endAtKnot` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurve](SCADAPI.Model.IScadApiSpaceCurve.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_DeleteLayer_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_"></a> DeleteLayer\(ComWrapper<IScadApiModel\>, long\)

```csharp
public static void DeleteLayer(this ComWrapper<IScadApiModel> source, long id)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_DeletePlane_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_"></a> DeletePlane\(ComWrapper<IScadApiModel\>, long\)

Delete a plane in this drawing without Undo; the last plane and external dependencies are rejected.

```csharp
public static void DeletePlane(this ComWrapper<IScadApiModel> source, long planeId)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_DeleteSpaceCurve_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_"></a> DeleteSpaceCurve\(ComWrapper<IScadApiModel\>, long\)

Delete a spatial curve in this drawing through native history.

```csharp
public static void DeleteSpaceCurve(this ComWrapper<IScadApiModel> source, long id)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_FindBlockDefinition_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_String_"></a> FindBlockDefinition\(ComWrapper<IScadApiModel\>, string\)

Find the block definition this drawing inserts by its type GUID, as TScadApiBlockInstanceInfo.TypeGuid
            gives it; a null wrapper if there is none.

```csharp
public static ComWrapper<IScadApiBlockDefinition> FindBlockDefinition(this ComWrapper<IScadApiModel> source, string typeGuid)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`typeGuid` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockDefinition](SCADAPI.Model.IScadApiBlockDefinition.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_FindLayer_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_"></a> FindLayer\(ComWrapper<IScadApiModel\>, long\)

Read a runtime layer by drawing-local ID.

```csharp
public static TScadApiLayerInfo FindLayer(this ComWrapper<IScadApiModel> source, long id)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [TScadApiLayerInfo](SCADAPI.Model.TScadApiLayerInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_FindPlane_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_"></a> FindPlane\(ComWrapper<IScadApiModel\>, long\)

```csharp
public static ComWrapper<IScadApiPlane> FindPlane(this ComWrapper<IScadApiModel> source, long id)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_FindSpaceCurve_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_"></a> FindSpaceCurve\(ComWrapper<IScadApiModel\>, long\)

```csharp
public static ComWrapper<IScadApiSpaceCurve> FindSpaceCurve(this ComWrapper<IScadApiModel> source, long id)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurve](SCADAPI.Model.IScadApiSpaceCurve.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_GetExportMode_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__"></a> GetExportMode\(ComWrapper<IScadApiModel\>\)

```csharp
public static TScadApiExportMode GetExportMode(this ComWrapper<IScadApiModel> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

#### Returns

 [TScadApiExportMode](SCADAPI.Model.TScadApiExportMode.md)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__"></a> GetInfo\(ComWrapper<IScadApiModel\>\)

Read the current model identity and plane count.

```csharp
public static TScadApiModelInfo GetInfo(this ComWrapper<IScadApiModel> model)
```

#### Parameters

`model` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

#### Returns

 [TScadApiModelInfo](SCADAPI.Model.TScadApiModelInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_GetLayer_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int32_"></a> GetLayer\(ComWrapper<IScadApiModel\>, int\)

Read a runtime layer by zero-based index.

```csharp
public static TScadApiLayerInfo GetLayer(this ComWrapper<IScadApiModel> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TScadApiLayerInfo](SCADAPI.Model.TScadApiLayerInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_GetLayerCount_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__"></a> GetLayerCount\(ComWrapper<IScadApiModel\>\)

Read the number of runtime layers in this drawing.

```csharp
public static int GetLayerCount(this ComWrapper<IScadApiModel> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_GetLayerStyle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_"></a> GetLayerStyle\(ComWrapper<IScadApiModel\>, long\)

Open a live style by drawing-local layer ID. Dispose the returned wrapper.

```csharp
public static ComWrapper<IScadApiLayerStyle> GetLayerStyle(this ComWrapper<IScadApiModel> model, long id)
```

#### Parameters

`model` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLayerStyle](SCADAPI.Model.IScadApiLayerStyle.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_GetPlane_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int32_"></a> GetPlane\(ComWrapper<IScadApiModel\>, int\)

Obtain a plane by zero-based index.

```csharp
public static ComWrapper<IScadApiPlane> GetPlane(this ComWrapper<IScadApiModel> model, int index)
```

#### Parameters

`model` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_GetSpaceCurve_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int32_"></a> GetSpaceCurve\(ComWrapper<IScadApiModel\>, int\)

```csharp
public static ComWrapper<IScadApiSpaceCurve> GetSpaceCurve(this ComWrapper<IScadApiModel> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurve](SCADAPI.Model.IScadApiSpaceCurve.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_GetSpaceCurveCount_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__"></a> GetSpaceCurveCount\(ComWrapper<IScadApiModel\>\)

```csharp
public static int GetSpaceCurveCount(this ComWrapper<IScadApiModel> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_ImportDxf_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_String_"></a> ImportDxf\(ComWrapper<IScadApiModel\>, string\)

Import a DXF file into this drawing as new planes, one native Undo step. Call UpdateGeometry to synchronize CAM.

```csharp
public static void ImportDxf(this ComWrapper<IScadApiModel> model, string filePath)
```

#### Parameters

`model` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_LoadBlockDefinition_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_String_"></a> LoadBlockDefinition\(ComWrapper<IScadApiModel\>, string\)

The native "Load from library" by the type GUID: the library file of that GUID with the highest
            version; a type the drawings of the project already have comes back with no file read.

```csharp
public static ComWrapper<IScadApiBlockDefinition> LoadBlockDefinition(this ComWrapper<IScadApiModel> source, string typeGuid)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`typeGuid` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockDefinition](SCADAPI.Model.IScadApiBlockDefinition.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_MovePlane_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_System_Int32_"></a> MovePlane\(ComWrapper<IScadApiModel\>, long, int\)

Exchange a plane with the plane at the zero-based index without Undo; an unchanged position is a no-op.

```csharp
public static void MovePlane(this ComWrapper<IScadApiModel> source, long planeId, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_PlaneCount_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__"></a> PlaneCount\(ComWrapper<IScadApiModel\>\)

```csharp
public static int PlaneCount(this ComWrapper<IScadApiModel> model)
```

#### Parameters

`model` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_SetExportMode_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__SCADAPI_Model_TScadApiExportMode_"></a> SetExportMode\(ComWrapper<IScadApiModel\>, TScadApiExportMode\)

```csharp
public static void SetExportMode(this ComWrapper<IScadApiModel> source, TScadApiExportMode value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`value` [TScadApiExportMode](SCADAPI.Model.TScadApiExportMode.md)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_SetLayerName_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_System_String_"></a> SetLayerName\(ComWrapper<IScadApiModel\>, long, string\)

```csharp
public static void SetLayerName(this ComWrapper<IScadApiModel> source, long id, string name)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_SetLayerSelectable_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_System_Boolean_"></a> SetLayerSelectable\(ComWrapper<IScadApiModel\>, long, bool\)

```csharp
public static void SetLayerSelectable(this ComWrapper<IScadApiModel> source, long id, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_SetLayerVisible_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_System_Boolean_"></a> SetLayerVisible\(ComWrapper<IScadApiModel\>, long, bool\)

```csharp
public static void SetLayerVisible(this ComWrapper<IScadApiModel> source, long id, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryAcceptExport_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__CAMAPI_ResultStatus_TResultStatus__"></a> TryAcceptExport\(ComWrapper<IScadApiModel\>, out TResultStatus\)

```csharp
public static void TryAcceptExport(this ComWrapper<IScadApiModel> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryAddLayer_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddLayer\(ComWrapper<IScadApiModel\>, string, out TResultStatus\)

```csharp
public static TScadApiLayerInfo TryAddLayer(this ComWrapper<IScadApiModel> source, string name, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiLayerInfo](SCADAPI.Model.TScadApiLayerInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryAddPlane_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_String_STTypes_TST3DMatrix_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddPlane\(ComWrapper<IScadApiModel\>, string, TST3DMatrix, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiPlane> TryAddPlane(this ComWrapper<IScadApiModel> source, string name, TST3DMatrix matrix, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryAddSpaceCurve_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurveChain__CAMAPI_ResultStatus_TResultStatus__"></a> TryAddSpaceCurve\(ComWrapper<IScadApiModel\>, ComWrapper<IScadApiSpaceCurveChain\>, out TResultStatus\)

Create from a bound buffer and return the native status. Success clears the buffer.

```csharp
public static ComWrapper<IScadApiSpaceCurve> TryAddSpaceCurve(this ComWrapper<IScadApiModel> source, ComWrapper<IScadApiSpaceCurveChain> chain, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`chain` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveChain](SCADAPI.Model.IScadApiSpaceCurveChain.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurve](SCADAPI.Model.IScadApiSpaceCurve.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryAddSpaceCurveSegment_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurveSegment__CAMAPI_ResultStatus_TResultStatus__"></a> TryAddSpaceCurveSegment\(ComWrapper<IScadApiModel\>, ComWrapper<IScadApiSpaceCurveSegment\>, out TResultStatus\)

Create from a bound buffer and return the native status. Success clears the buffer.

```csharp
public static ComWrapper<IScadApiSpaceCurve> TryAddSpaceCurveSegment(this ComWrapper<IScadApiModel> source, ComWrapper<IScadApiSpaceCurveSegment> segment, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`segment` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveSegment](SCADAPI.Model.IScadApiSpaceCurveSegment.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurve](SCADAPI.Model.IScadApiSpaceCurve.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryAnalyzeDrawing_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryAnalyzeDrawing\(ComWrapper<IScadApiModel\>, long, out TResultStatus\)

The drawing analysis of a plane. Return the native status.

```csharp
public static int TryAnalyzeDrawing(this ComWrapper<IScadApiModel> model, long planeId, out TResultStatus status)
```

#### Parameters

`model` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryCopyPlane_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TryCopyPlane\(ComWrapper<IScadApiModel\>, long, string, out TResultStatus\)

Copy a plane within this drawing with new IDs and no Undo. Return the native status.

```csharp
public static ComWrapper<IScadApiPlane> TryCopyPlane(this ComWrapper<IScadApiModel> source, long planeId, string name, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryCreateSpaceCurveChain_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_String_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateSpaceCurveChain\(ComWrapper<IScadApiModel\>, string, double, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiSpaceCurveChain> TryCreateSpaceCurveChain(this ComWrapper<IScadApiModel> source, string name, double tolerance, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveChain](SCADAPI.Model.IScadApiSpaceCurveChain.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryCreateSpaceCurveSegment_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateSpaceCurveSegment\(ComWrapper<IScadApiModel\>, string, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiSpaceCurveSegment> TryCreateSpaceCurveSegment(this ComWrapper<IScadApiModel> source, string name, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveSegment](SCADAPI.Model.IScadApiSpaceCurveSegment.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryCreateSpaceCurveSpan_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_String_System_Int64_System_Double_System_Double_System_Boolean_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateSpaceCurveSpan\(ComWrapper<IScadApiModel\>, string, long, double, double, bool, bool, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiSpaceCurve> TryCreateSpaceCurveSpan(this ComWrapper<IScadApiModel> source, string name, long sourceId, double startLengthFraction, double endLengthFraction, bool startAtKnot, bool endAtKnot, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`sourceId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`startLengthFraction` [double](https://learn.microsoft.com/dotnet/api/system.double)

`endLengthFraction` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAtKnot` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`endAtKnot` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurve](SCADAPI.Model.IScadApiSpaceCurve.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryDeleteLayer_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryDeleteLayer\(ComWrapper<IScadApiModel\>, long, out TResultStatus\)

```csharp
public static void TryDeleteLayer(this ComWrapper<IScadApiModel> source, long id, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryDeletePlane_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryDeletePlane\(ComWrapper<IScadApiModel\>, long, out TResultStatus\)

Delete a plane in this drawing without Undo; the last plane and external dependencies are rejected. Return the native status.

```csharp
public static void TryDeletePlane(this ComWrapper<IScadApiModel> source, long planeId, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryDeleteSpaceCurve_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryDeleteSpaceCurve\(ComWrapper<IScadApiModel\>, long, out TResultStatus\)

Delete a spatial curve in this drawing through native history. Return the native status.

```csharp
public static void TryDeleteSpaceCurve(this ComWrapper<IScadApiModel> source, long id, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryFindBlockDefinition_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TryFindBlockDefinition\(ComWrapper<IScadApiModel\>, string, out TResultStatus\)

Find the block definition by its type GUID and return the native status.

```csharp
public static ComWrapper<IScadApiBlockDefinition> TryFindBlockDefinition(this ComWrapper<IScadApiModel> source, string typeGuid, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`typeGuid` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockDefinition](SCADAPI.Model.IScadApiBlockDefinition.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryFindLayer_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryFindLayer\(ComWrapper<IScadApiModel\>, long, out TResultStatus\)

```csharp
public static TScadApiLayerInfo TryFindLayer(this ComWrapper<IScadApiModel> source, long id, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiLayerInfo](SCADAPI.Model.TScadApiLayerInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryFindPlane_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryFindPlane\(ComWrapper<IScadApiModel\>, long, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiPlane> TryFindPlane(this ComWrapper<IScadApiModel> source, long id, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryFindSpaceCurve_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryFindSpaceCurve\(ComWrapper<IScadApiModel\>, long, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiSpaceCurve> TryFindSpaceCurve(this ComWrapper<IScadApiModel> source, long id, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurve](SCADAPI.Model.IScadApiSpaceCurve.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryGetExportMode_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetExportMode\(ComWrapper<IScadApiModel\>, out TResultStatus\)

```csharp
public static TScadApiExportMode TryGetExportMode(this ComWrapper<IScadApiModel> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiExportMode](SCADAPI.Model.TScadApiExportMode.md)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadApiModel\>, out TResultStatus\)

```csharp
public static TScadApiModelInfo TryGetInfo(this ComWrapper<IScadApiModel> model, out TResultStatus status)
```

#### Parameters

`model` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiModelInfo](SCADAPI.Model.TScadApiModelInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryGetLayer_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetLayer\(ComWrapper<IScadApiModel\>, int, out TResultStatus\)

```csharp
public static TScadApiLayerInfo TryGetLayer(this ComWrapper<IScadApiModel> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiLayerInfo](SCADAPI.Model.TScadApiLayerInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryGetLayerCount_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetLayerCount\(ComWrapper<IScadApiModel\>, out TResultStatus\)

```csharp
public static int TryGetLayerCount(this ComWrapper<IScadApiModel> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryGetLayerStyle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetLayerStyle\(ComWrapper<IScadApiModel\>, long, out TResultStatus\)

Open a layer style and return its status. A missing layer gives a null wrapper with an error.

```csharp
public static ComWrapper<IScadApiLayerStyle> TryGetLayerStyle(this ComWrapper<IScadApiModel> model, long id, out TResultStatus status)
```

#### Parameters

`model` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLayerStyle](SCADAPI.Model.IScadApiLayerStyle.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryGetPlane_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetPlane\(ComWrapper<IScadApiModel\>, int, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiPlane> TryGetPlane(this ComWrapper<IScadApiModel> model, int index, out TResultStatus status)
```

#### Parameters

`model` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryGetSpaceCurve_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSpaceCurve\(ComWrapper<IScadApiModel\>, int, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiSpaceCurve> TryGetSpaceCurve(this ComWrapper<IScadApiModel> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurve](SCADAPI.Model.IScadApiSpaceCurve.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryGetSpaceCurveCount_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSpaceCurveCount\(ComWrapper<IScadApiModel\>, out TResultStatus\)

```csharp
public static int TryGetSpaceCurveCount(this ComWrapper<IScadApiModel> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryImportDxf_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TryImportDxf\(ComWrapper<IScadApiModel\>, string, out TResultStatus\)

Import a DXF file into this drawing as new planes. Return the native status.

```csharp
public static void TryImportDxf(this ComWrapper<IScadApiModel> model, string filePath, out TResultStatus status)
```

#### Parameters

`model` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryLoadBlockDefinition_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TryLoadBlockDefinition\(ComWrapper<IScadApiModel\>, string, out TResultStatus\)

LoadBlockDefinition and return the native status.

```csharp
public static ComWrapper<IScadApiBlockDefinition> TryLoadBlockDefinition(this ComWrapper<IScadApiModel> source, string typeGuid, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`typeGuid` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockDefinition](SCADAPI.Model.IScadApiBlockDefinition.md)\>

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryMovePlane_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryMovePlane\(ComWrapper<IScadApiModel\>, long, int, out TResultStatus\)

Exchange a plane with the plane at the zero-based index without Undo; an unchanged position is a no-op. Return the native status.

```csharp
public static void TryMovePlane(this ComWrapper<IScadApiModel> source, long planeId, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TrySetExportMode_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__SCADAPI_Model_TScadApiExportMode_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetExportMode\(ComWrapper<IScadApiModel\>, TScadApiExportMode, out TResultStatus\)

```csharp
public static void TrySetExportMode(this ComWrapper<IScadApiModel> source, TScadApiExportMode value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`value` [TScadApiExportMode](SCADAPI.Model.TScadApiExportMode.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TrySetLayerName_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetLayerName\(ComWrapper<IScadApiModel\>, long, string, out TResultStatus\)

```csharp
public static void TrySetLayerName(this ComWrapper<IScadApiModel> source, long id, string name, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TrySetLayerSelectable_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetLayerSelectable\(ComWrapper<IScadApiModel\>, long, bool, out TResultStatus\)

```csharp
public static void TrySetLayerSelectable(this ComWrapper<IScadApiModel> source, long id, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TrySetLayerVisible_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__System_Int64_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetLayerVisible\(ComWrapper<IScadApiModel\>, long, bool, out TResultStatus\)

```csharp
public static void TrySetLayerVisible(this ComWrapper<IScadApiModel> source, long id, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_TryUpdateGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__CAMAPI_ResultStatus_TResultStatus__"></a> TryUpdateGeometry\(ComWrapper<IScadApiModel\>, out TResultStatus\)

```csharp
public static void TryUpdateGeometry(this ComWrapper<IScadApiModel> model, out TResultStatus status)
```

#### Parameters

`model` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadModelHelper_UpdateGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiModel__"></a> UpdateGeometry\(ComWrapper<IScadApiModel\>\)

Publish changes using the drawing's export settings; does not save the project file.

```csharp
public static void UpdateGeometry(this ComWrapper<IScadApiModel> model)
```

#### Parameters

`model` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

