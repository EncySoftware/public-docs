# <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveSegmentHelper"></a> Class ScadIpcSpaceCurveSegmentHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcSpaceCurveSegment](SCADIPC.Model.IScadIpcSpaceCurveSegment.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcSpaceCurveSegmentHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcSpaceCurveSegmentHelper](SCADIPC.DotnetHelper.ScadIpcSpaceCurveSegmentHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveSegmentHelper_AddNode_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurveSegment__System_Int64_System_Int64_System_Int32_"></a> AddNode\(ComWrapper<IScadIpcSpaceCurveSegment\>, long, long, int\)

```csharp
public static void AddNode(this ComWrapper<IScadIpcSpaceCurveSegment> source, long planeId, long objectId, int pointIndex)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveSegment](SCADIPC.Model.IScadIpcSpaceCurveSegment.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`objectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`pointIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveSegmentHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurveSegment__"></a> Clear\(ComWrapper<IScadIpcSpaceCurveSegment\>\)

```csharp
public static void Clear(this ComWrapper<IScadIpcSpaceCurveSegment> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveSegment](SCADIPC.Model.IScadIpcSpaceCurveSegment.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveSegmentHelper_GetCount_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurveSegment__"></a> GetCount\(ComWrapper<IScadIpcSpaceCurveSegment\>\)

```csharp
public static int GetCount(this ComWrapper<IScadIpcSpaceCurveSegment> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveSegment](SCADIPC.Model.IScadIpcSpaceCurveSegment.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveSegmentHelper_GetNode_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurveSegment__System_Int32_"></a> GetNode\(ComWrapper<IScadIpcSpaceCurveSegment\>, int\)

```csharp
public static TScadApiSpaceCurveNode GetNode(this ComWrapper<IScadIpcSpaceCurveSegment> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveSegment](SCADIPC.Model.IScadIpcSpaceCurveSegment.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TScadApiSpaceCurveNode](SCADAPI.Model.TScadApiSpaceCurveNode.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveSegmentHelper_TryAddNode_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurveSegment__System_Int64_System_Int64_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddNode\(ComWrapper<IScadIpcSpaceCurveSegment\>, long, long, int, out TResultStatus\)

```csharp
public static void TryAddNode(this ComWrapper<IScadIpcSpaceCurveSegment> source, long planeId, long objectId, int pointIndex, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveSegment](SCADIPC.Model.IScadIpcSpaceCurveSegment.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`objectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`pointIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveSegmentHelper_TryClear_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurveSegment__CAMAPI_ResultStatus_TResultStatus__"></a> TryClear\(ComWrapper<IScadIpcSpaceCurveSegment\>, out TResultStatus\)

```csharp
public static void TryClear(this ComWrapper<IScadIpcSpaceCurveSegment> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveSegment](SCADIPC.Model.IScadIpcSpaceCurveSegment.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveSegmentHelper_TryGetCount_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurveSegment__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetCount\(ComWrapper<IScadIpcSpaceCurveSegment\>, out TResultStatus\)

```csharp
public static int TryGetCount(this ComWrapper<IScadIpcSpaceCurveSegment> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveSegment](SCADIPC.Model.IScadIpcSpaceCurveSegment.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveSegmentHelper_TryGetNode_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurveSegment__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetNode\(ComWrapper<IScadIpcSpaceCurveSegment\>, int, out TResultStatus\)

```csharp
public static TScadApiSpaceCurveNode TryGetNode(this ComWrapper<IScadIpcSpaceCurveSegment> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveSegment](SCADIPC.Model.IScadIpcSpaceCurveSegment.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiSpaceCurveNode](SCADAPI.Model.TScadApiSpaceCurveNode.md)

