# <a id="SCADAPI_DotnetHelper_ScadSpaceCurveSegmentHelper"></a> Class ScadSpaceCurveSegmentHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Build a dependent spatial segment from two zero-based nodes.

```csharp
public static class ScadSpaceCurveSegmentHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadSpaceCurveSegmentHelper](SCADAPI.DotnetHelper.ScadSpaceCurveSegmentHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveSegmentHelper_AddNode_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurveSegment__System_Int64_System_Int64_System_Int32_"></a> AddNode\(ComWrapper<IScadApiSpaceCurveSegment\>, long, long, int\)

```csharp
public static void AddNode(this ComWrapper<IScadApiSpaceCurveSegment> source, long planeId, long objectId, int pointIndex)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveSegment](SCADAPI.Model.IScadApiSpaceCurveSegment.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`objectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`pointIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveSegmentHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurveSegment__"></a> Clear\(ComWrapper<IScadApiSpaceCurveSegment\>\)

```csharp
public static void Clear(this ComWrapper<IScadApiSpaceCurveSegment> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveSegment](SCADAPI.Model.IScadApiSpaceCurveSegment.md)\>

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveSegmentHelper_GetCount_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurveSegment__"></a> GetCount\(ComWrapper<IScadApiSpaceCurveSegment\>\)

```csharp
public static int GetCount(this ComWrapper<IScadApiSpaceCurveSegment> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveSegment](SCADAPI.Model.IScadApiSpaceCurveSegment.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveSegmentHelper_GetNode_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurveSegment__System_Int32_"></a> GetNode\(ComWrapper<IScadApiSpaceCurveSegment\>, int\)

```csharp
public static TScadApiSpaceCurveNode GetNode(this ComWrapper<IScadApiSpaceCurveSegment> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveSegment](SCADAPI.Model.IScadApiSpaceCurveSegment.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TScadApiSpaceCurveNode](SCADAPI.Model.TScadApiSpaceCurveNode.md)

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveSegmentHelper_TryAddNode_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurveSegment__System_Int64_System_Int64_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddNode\(ComWrapper<IScadApiSpaceCurveSegment\>, long, long, int, out TResultStatus\)

```csharp
public static void TryAddNode(this ComWrapper<IScadApiSpaceCurveSegment> source, long planeId, long objectId, int pointIndex, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveSegment](SCADAPI.Model.IScadApiSpaceCurveSegment.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`objectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`pointIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveSegmentHelper_TryClear_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurveSegment__CAMAPI_ResultStatus_TResultStatus__"></a> TryClear\(ComWrapper<IScadApiSpaceCurveSegment\>, out TResultStatus\)

```csharp
public static void TryClear(this ComWrapper<IScadApiSpaceCurveSegment> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveSegment](SCADAPI.Model.IScadApiSpaceCurveSegment.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveSegmentHelper_TryGetCount_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurveSegment__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetCount\(ComWrapper<IScadApiSpaceCurveSegment\>, out TResultStatus\)

```csharp
public static int TryGetCount(this ComWrapper<IScadApiSpaceCurveSegment> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveSegment](SCADAPI.Model.IScadApiSpaceCurveSegment.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveSegmentHelper_TryGetNode_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurveSegment__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetNode\(ComWrapper<IScadApiSpaceCurveSegment\>, int, out TResultStatus\)

```csharp
public static TScadApiSpaceCurveNode TryGetNode(this ComWrapper<IScadApiSpaceCurveSegment> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveSegment](SCADAPI.Model.IScadApiSpaceCurveSegment.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiSpaceCurveNode](SCADAPI.Model.TScadApiSpaceCurveNode.md)

