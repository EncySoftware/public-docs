# <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper"></a> Class ScadIpcModelHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcModel](SCADIPC.Model.IScadIpcModel.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcModelHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcModelHelper](SCADIPC.DotnetHelper.ScadIpcModelHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_AcceptExport_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__"></a> AcceptExport\(ComWrapper<IScadIpcModel\>\)

Explicitly accept all top-level objects, including space objects. No Undo or CAM synchronization.

```csharp
public static void AcceptExport(this ComWrapper<IScadIpcModel> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_AddPlane_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_String_STTypes_TST3DMatrix_"></a> AddPlane\(ComWrapper<IScadIpcModel\>, string, TST3DMatrix\)

Create a plane without activating it. Matches native plane operations: no Undo.

```csharp
public static ComWrapper<IScadIpcPlane> AddPlane(this ComWrapper<IScadIpcModel> source, string name, TST3DMatrix matrix)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_AddSpaceCurve_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurveChain__"></a> AddSpaceCurve\(ComWrapper<IScadIpcModel\>, ComWrapper<IScadIpcSpaceCurveChain\>?\)

Create one dependent curve from a nonempty chain returned by this model.
            Name and tolerance come from CreateSpaceCurveChain. Sources are revalidated.
            Success adds one native Undo step and clears the buffer; failure retains it.
            Null, foreign and reloaded buffers are rejected before mutation.

```csharp
public static ComWrapper<IScadIpcSpaceCurve> AddSpaceCurve(this ComWrapper<IScadIpcModel> source, ComWrapper<IScadIpcSpaceCurveChain>? chain)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`chain` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveChain](SCADIPC.Model.IScadIpcSpaceCurveChain.md)\>?

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_AddSpaceCurveSegment_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurveSegment__"></a> AddSpaceCurveSegment\(ComWrapper<IScadIpcModel\>, ComWrapper<IScadIpcSpaceCurveSegment\>?\)

Create one dependent curve from a two-node buffer returned by this model.
            Name comes from CreateSpaceCurveSegment. Nodes are revalidated.
            Success adds one native Undo step and clears the buffer; failure retains it.
            Null, foreign and reloaded buffers are rejected before mutation.

```csharp
public static ComWrapper<IScadIpcSpaceCurve> AddSpaceCurveSegment(this ComWrapper<IScadIpcModel> source, ComWrapper<IScadIpcSpaceCurveSegment>? segment)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`segment` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveSegment](SCADIPC.Model.IScadIpcSpaceCurveSegment.md)\>?

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_CopyPlane_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_Int64_System_String_"></a> CopyPlane\(ComWrapper<IScadIpcModel\>, long, string\)

Copy a plane within this drawing with new IDs; no Undo. External dependencies are rejected.

```csharp
public static ComWrapper<IScadIpcPlane> CopyPlane(this ComWrapper<IScadIpcModel> source, long planeId, string name)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_CreateSpaceCurveChain_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_String_System_Double_"></a> CreateSpaceCurveChain\(ComWrapper<IScadIpcModel\>, string, double\)

Create a detached ordered spatial-curve chain. Tolerance is finite and in [0.0001, 1]. Name may be empty for the native default.

```csharp
public static ComWrapper<IScadIpcSpaceCurveChain> CreateSpaceCurveChain(this ComWrapper<IScadIpcModel> source, string name, double tolerance)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveChain](SCADIPC.Model.IScadIpcSpaceCurveChain.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_CreateSpaceCurveSegment_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_String_"></a> CreateSpaceCurveSegment\(ComWrapper<IScadIpcModel\>, string\)

Create a detached spatial segment from exactly two nodes. The
            node index is zero-based; surfaces and host model vertices are not
            accepted by this API.

```csharp
public static ComWrapper<IScadIpcSpaceCurveSegment> CreateSpaceCurveSegment(this ComWrapper<IScadIpcModel> source, string name)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveSegment](SCADIPC.Model.IScadIpcSpaceCurveSegment.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_CreateSpaceCurveSpan_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_String_System_Int64_System_Double_System_Double_System_Boolean_System_Boolean_"></a> CreateSpaceCurveSpan\(ComWrapper<IScadIpcModel\>, string, long, double, double, bool, bool\)

Create an associative span of an existing spatial curve. StartLengthFraction/EndLengthFraction
            are arc-length fractions in [0, 1]. On a closed source, EndLengthFraction &lt;= StartLengthFraction
            denotes the wrap through the seam; on an open source the range is forward.

```csharp
public static ComWrapper<IScadIpcSpaceCurve> CreateSpaceCurveSpan(this ComWrapper<IScadIpcModel> source, string name, long sourceId, double startLengthFraction, double endLengthFraction, bool startAtKnot, bool endAtKnot)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`sourceId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`startLengthFraction` [double](https://learn.microsoft.com/dotnet/api/system.double)

`endLengthFraction` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAtKnot` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`endAtKnot` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_DeletePlane_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_Int64_"></a> DeletePlane\(ComWrapper<IScadIpcModel\>, long\)

Delete a plane by drawing-local ID without Undo. The last plane and external dependencies are rejected.

```csharp
public static void DeletePlane(this ComWrapper<IScadIpcModel> source, long planeId)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_DeleteSpaceCurve_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_Int64_"></a> DeleteSpaceCurve\(ComWrapper<IScadIpcModel\>, long\)

Delete a spatial curve by drawing-local ID through native history. Missing IDs report an error.

```csharp
public static void DeleteSpaceCurve(this ComWrapper<IScadIpcModel> source, long id)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_FindBlockDefinition_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_String_"></a> FindBlockDefinition\(ComWrapper<IScadIpcModel\>, string\)

The block definition this drawing inserts by its type GUID, in the form
            TScadApiBlockInstanceInfo.TypeGuid gives: the definitions of the drawings of this CAM project.
            Null with success if there is none; a text that is no GUID is an error. Script-controlled
            definitions are not found.

```csharp
public static ComWrapper<IScadIpcBlockDefinition> FindBlockDefinition(this ComWrapper<IScadIpcModel> source, string typeGuid)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`typeGuid` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockDefinition](SCADIPC.Model.IScadIpcBlockDefinition.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_FindPlane_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_Int64_"></a> FindPlane\(ComWrapper<IScadIpcModel\>, long\)

Null with success if this drawing does not contain the ID.

```csharp
public static ComWrapper<IScadIpcPlane> FindPlane(this ComWrapper<IScadIpcModel> source, long id)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_FindSpaceCurve_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_Int64_"></a> FindSpaceCurve\(ComWrapper<IScadIpcModel\>, long\)

```csharp
public static ComWrapper<IScadIpcSpaceCurve> FindSpaceCurve(this ComWrapper<IScadIpcModel> source, long id)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_GetExportMode_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__"></a> GetExportMode\(ComWrapper<IScadIpcModel\>\)

```csharp
public static TScadApiExportMode GetExportMode(this ComWrapper<IScadIpcModel> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

#### Returns

 [TScadApiExportMode](SCADAPI.Model.TScadApiExportMode.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__"></a> GetInfo\(ComWrapper<IScadIpcModel\>\)

```csharp
public static TScadApiModelInfo GetInfo(this ComWrapper<IScadIpcModel> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

#### Returns

 [TScadApiModelInfo](SCADAPI.Model.TScadApiModelInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_GetPlane_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_Int32_"></a> GetPlane\(ComWrapper<IScadIpcModel\>, int\)

Get a plane by zero-based index.

```csharp
public static ComWrapper<IScadIpcPlane> GetPlane(this ComWrapper<IScadIpcModel> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_GetSpaceCurve_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_Int32_"></a> GetSpaceCurve\(ComWrapper<IScadIpcModel\>, int\)

```csharp
public static ComWrapper<IScadIpcSpaceCurve> GetSpaceCurve(this ComWrapper<IScadIpcModel> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_GetSpaceCurveCount_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__"></a> GetSpaceCurveCount\(ComWrapper<IScadIpcModel\>\)

```csharp
public static int GetSpaceCurveCount(this ComWrapper<IScadIpcModel> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_ImportDxf_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_String_"></a> ImportDxf\(ComWrapper<IScadIpcModel\>, string\)

Import a DXF file into this drawing like the native import into an open drawing: new planes named
            after the file are appended, existing planes are kept, the import is one native Undo step. The active drawing
            and this drawing's current plane stay as they were; the active plane loses its selection and interactive command.
            Lengths come in the project's units: the file's units ($INSUNITS) are converted, a file without units counts as
            millimetres. A missing file, a file without importable geometry and an unlicensed DXF import report an error.
            Call UpdateGeometry to synchronize CAM.

```csharp
public static void ImportDxf(this ComWrapper<IScadIpcModel> source, string filePath)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_LoadBlockDefinition_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_String_"></a> LoadBlockDefinition\(ComWrapper<IScadIpcModel\>, string\)

The native "Load from library" by the type GUID, in the form TScadApiBlockInstanceInfo.TypeGuid
            gives: the file of that GUID with the highest version in the block library folder, with its nested
            types, whatever the file dates and names. A type the drawings of this CAM project already have comes
            back with no file read. No Undo step. No library folder, no file of the GUID, a text that is no GUID and
            a file the library cannot read are errors, the last in English as "SCAD block library: " and the type
            and the reason, not the translated text the property panel shows. Refused while a tool is
            open.

```csharp
public static ComWrapper<IScadIpcBlockDefinition> LoadBlockDefinition(this ComWrapper<IScadIpcModel> source, string typeGuid)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`typeGuid` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockDefinition](SCADIPC.Model.IScadIpcBlockDefinition.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_MovePlane_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_Int64_System_Int32_"></a> MovePlane\(ComWrapper<IScadIpcModel\>, long, int\)

Exchange a plane with the plane at the zero-based index; no Undo. An unchanged position is a no-op.

```csharp
public static void MovePlane(this ComWrapper<IScadIpcModel> source, long planeId, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_SetExportMode_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__SCADAPI_Model_TScadApiExportMode_"></a> SetExportMode\(ComWrapper<IScadIpcModel\>, TScadApiExportMode\)

Native mode change; entering Deferred accepts the existing baseline. No Undo or CAM synchronization.

```csharp
public static void SetExportMode(this ComWrapper<IScadIpcModel> source, TScadApiExportMode value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`value` [TScadApiExportMode](SCADAPI.Model.TScadApiExportMode.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_TryAcceptExport_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__CAMAPI_ResultStatus_TResultStatus__"></a> TryAcceptExport\(ComWrapper<IScadIpcModel\>, out TResultStatus\)

```csharp
public static void TryAcceptExport(this ComWrapper<IScadIpcModel> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_TryAddPlane_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_String_STTypes_TST3DMatrix_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddPlane\(ComWrapper<IScadIpcModel\>, string, TST3DMatrix, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcPlane> TryAddPlane(this ComWrapper<IScadIpcModel> source, string name, TST3DMatrix matrix, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_TryAddSpaceCurve_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurveChain__CAMAPI_ResultStatus_TResultStatus__"></a> TryAddSpaceCurve\(ComWrapper<IScadIpcModel\>, ComWrapper<IScadIpcSpaceCurveChain\>?, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcSpaceCurve> TryAddSpaceCurve(this ComWrapper<IScadIpcModel> source, ComWrapper<IScadIpcSpaceCurveChain>? chain, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`chain` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveChain](SCADIPC.Model.IScadIpcSpaceCurveChain.md)\>?

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_TryAddSpaceCurveSegment_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurveSegment__CAMAPI_ResultStatus_TResultStatus__"></a> TryAddSpaceCurveSegment\(ComWrapper<IScadIpcModel\>, ComWrapper<IScadIpcSpaceCurveSegment\>?, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcSpaceCurve> TryAddSpaceCurveSegment(this ComWrapper<IScadIpcModel> source, ComWrapper<IScadIpcSpaceCurveSegment>? segment, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`segment` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveSegment](SCADIPC.Model.IScadIpcSpaceCurveSegment.md)\>?

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_TryCopyPlane_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_Int64_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TryCopyPlane\(ComWrapper<IScadIpcModel\>, long, string, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcPlane> TryCopyPlane(this ComWrapper<IScadIpcModel> source, long planeId, string name, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_TryCreateSpaceCurveChain_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_String_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateSpaceCurveChain\(ComWrapper<IScadIpcModel\>, string, double, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcSpaceCurveChain> TryCreateSpaceCurveChain(this ComWrapper<IScadIpcModel> source, string name, double tolerance, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveChain](SCADIPC.Model.IScadIpcSpaceCurveChain.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_TryCreateSpaceCurveSegment_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateSpaceCurveSegment\(ComWrapper<IScadIpcModel\>, string, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcSpaceCurveSegment> TryCreateSpaceCurveSegment(this ComWrapper<IScadIpcModel> source, string name, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveSegment](SCADIPC.Model.IScadIpcSpaceCurveSegment.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_TryCreateSpaceCurveSpan_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_String_System_Int64_System_Double_System_Double_System_Boolean_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TryCreateSpaceCurveSpan\(ComWrapper<IScadIpcModel\>, string, long, double, double, bool, bool, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcSpaceCurve> TryCreateSpaceCurveSpan(this ComWrapper<IScadIpcModel> source, string name, long sourceId, double startLengthFraction, double endLengthFraction, bool startAtKnot, bool endAtKnot, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`sourceId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`startLengthFraction` [double](https://learn.microsoft.com/dotnet/api/system.double)

`endLengthFraction` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAtKnot` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`endAtKnot` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_TryDeletePlane_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryDeletePlane\(ComWrapper<IScadIpcModel\>, long, out TResultStatus\)

```csharp
public static void TryDeletePlane(this ComWrapper<IScadIpcModel> source, long planeId, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_TryDeleteSpaceCurve_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryDeleteSpaceCurve\(ComWrapper<IScadIpcModel\>, long, out TResultStatus\)

```csharp
public static void TryDeleteSpaceCurve(this ComWrapper<IScadIpcModel> source, long id, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_TryFindBlockDefinition_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TryFindBlockDefinition\(ComWrapper<IScadIpcModel\>, string, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcBlockDefinition> TryFindBlockDefinition(this ComWrapper<IScadIpcModel> source, string typeGuid, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`typeGuid` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockDefinition](SCADIPC.Model.IScadIpcBlockDefinition.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_TryFindPlane_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryFindPlane\(ComWrapper<IScadIpcModel\>, long, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcPlane> TryFindPlane(this ComWrapper<IScadIpcModel> source, long id, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_TryFindSpaceCurve_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryFindSpaceCurve\(ComWrapper<IScadIpcModel\>, long, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcSpaceCurve> TryFindSpaceCurve(this ComWrapper<IScadIpcModel> source, long id, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_TryGetExportMode_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetExportMode\(ComWrapper<IScadIpcModel\>, out TResultStatus\)

```csharp
public static TScadApiExportMode TryGetExportMode(this ComWrapper<IScadIpcModel> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiExportMode](SCADAPI.Model.TScadApiExportMode.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadIpcModel\>, out TResultStatus\)

```csharp
public static TScadApiModelInfo TryGetInfo(this ComWrapper<IScadIpcModel> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiModelInfo](SCADAPI.Model.TScadApiModelInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_TryGetPlane_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetPlane\(ComWrapper<IScadIpcModel\>, int, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcPlane> TryGetPlane(this ComWrapper<IScadIpcModel> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPlane](SCADIPC.Model.IScadIpcPlane.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_TryGetSpaceCurve_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSpaceCurve\(ComWrapper<IScadIpcModel\>, int, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcSpaceCurve> TryGetSpaceCurve(this ComWrapper<IScadIpcModel> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_TryGetSpaceCurveCount_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSpaceCurveCount\(ComWrapper<IScadIpcModel\>, out TResultStatus\)

```csharp
public static int TryGetSpaceCurveCount(this ComWrapper<IScadIpcModel> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_TryImportDxf_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TryImportDxf\(ComWrapper<IScadIpcModel\>, string, out TResultStatus\)

```csharp
public static void TryImportDxf(this ComWrapper<IScadIpcModel> source, string filePath, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_TryLoadBlockDefinition_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TryLoadBlockDefinition\(ComWrapper<IScadIpcModel\>, string, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcBlockDefinition> TryLoadBlockDefinition(this ComWrapper<IScadIpcModel> source, string typeGuid, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`typeGuid` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockDefinition](SCADIPC.Model.IScadIpcBlockDefinition.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_TryMovePlane_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__System_Int64_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryMovePlane\(ComWrapper<IScadIpcModel\>, long, int, out TResultStatus\)

```csharp
public static void TryMovePlane(this ComWrapper<IScadIpcModel> source, long planeId, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_TrySetExportMode_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__SCADAPI_Model_TScadApiExportMode_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetExportMode\(ComWrapper<IScadIpcModel\>, TScadApiExportMode, out TResultStatus\)

```csharp
public static void TrySetExportMode(this ComWrapper<IScadIpcModel> source, TScadApiExportMode value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`value` [TScadApiExportMode](SCADAPI.Model.TScadApiExportMode.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_TryUpdateGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__CAMAPI_ResultStatus_TResultStatus__"></a> TryUpdateGeometry\(ComWrapper<IScadIpcModel\>, out TResultStatus\)

```csharp
public static void TryUpdateGeometry(this ComWrapper<IScadIpcModel> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcModelHelper_UpdateGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcModel__"></a> UpdateGeometry\(ComWrapper<IScadIpcModel\>\)

Synchronize this drawing to CAM using its current export settings. Does not save the project file.

```csharp
public static void UpdateGeometry(this ComWrapper<IScadIpcModel> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcModel](SCADIPC.Model.IScadIpcModel.md)\>

