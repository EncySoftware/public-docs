# <a id="SCADIPC_DotnetHelper_ScadIpcHatchHelper"></a> Class ScadIpcHatchHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcHatch](SCADIPC.Model.IScadIpcHatch.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcHatchHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcHatchHelper](SCADIPC.DotnetHelper.ScadIpcHatchHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcHatchHelper_GetBoundaryId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcHatch__System_Int32_"></a> GetBoundaryId\(ComWrapper<IScadIpcHatch\>, int\)

Read a native boundary object ID by zero-based index; boundaries remain external objects.

```csharp
public static long GetBoundaryId(this ComWrapper<IScadIpcHatch> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcHatch](SCADIPC.Model.IScadIpcHatch.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcHatchHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcHatch__"></a> GetInfo\(ComWrapper<IScadIpcHatch\>\)

Read native seed, radians, spacing and counts. Segments are copied render data, not owned objects.

```csharp
public static TScadApiHatchInfo GetInfo(this ComWrapper<IScadIpcHatch> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcHatch](SCADIPC.Model.IScadIpcHatch.md)\>

#### Returns

 [TScadApiHatchInfo](SCADAPI.Model.TScadApiHatchInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcHatchHelper_GetSegment_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcHatch__System_Int32_"></a> GetSegment\(ComWrapper<IScadIpcHatch\>, int\)

Read a copied hatch segment by zero-based index.

```csharp
public static TScadApiHatchSegment GetSegment(this ComWrapper<IScadIpcHatch> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcHatch](SCADIPC.Model.IScadIpcHatch.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TScadApiHatchSegment](SCADAPI.Model.TScadApiHatchSegment.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcHatchHelper_Rebuild_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcHatch__"></a> Rebuild\(ComWrapper<IScadIpcHatch\>\)

Explicitly recompute the native hatch in its plane. Does not accept export or publish CAM. An unchanged result preserves Redo.

```csharp
public static void Rebuild(this ComWrapper<IScadIpcHatch> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcHatch](SCADIPC.Model.IScadIpcHatch.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcHatchHelper_SetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcHatch__SCADAPI_Model_TScadApiHatchGeometry_"></a> SetGeometry\(ComWrapper<IScadIpcHatch\>, TScadApiHatchGeometry\)

Find the visible snap-enabled boundary from the seed and rebuild with native algorithms. One Undo; exact no-op preserves Redo. Step is in model units.

```csharp
public static void SetGeometry(this ComWrapper<IScadIpcHatch> source, TScadApiHatchGeometry value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcHatch](SCADIPC.Model.IScadIpcHatch.md)\>

`value` [TScadApiHatchGeometry](SCADAPI.Model.TScadApiHatchGeometry.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcHatchHelper_TryGetBoundaryId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcHatch__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetBoundaryId\(ComWrapper<IScadIpcHatch\>, int, out TResultStatus\)

```csharp
public static long TryGetBoundaryId(this ComWrapper<IScadIpcHatch> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcHatch](SCADIPC.Model.IScadIpcHatch.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcHatchHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcHatch__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadIpcHatch\>, out TResultStatus\)

```csharp
public static TScadApiHatchInfo TryGetInfo(this ComWrapper<IScadIpcHatch> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcHatch](SCADIPC.Model.IScadIpcHatch.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiHatchInfo](SCADAPI.Model.TScadApiHatchInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcHatchHelper_TryGetSegment_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcHatch__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSegment\(ComWrapper<IScadIpcHatch\>, int, out TResultStatus\)

```csharp
public static TScadApiHatchSegment TryGetSegment(this ComWrapper<IScadIpcHatch> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcHatch](SCADIPC.Model.IScadIpcHatch.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiHatchSegment](SCADAPI.Model.TScadApiHatchSegment.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcHatchHelper_TryRebuild_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcHatch__CAMAPI_ResultStatus_TResultStatus__"></a> TryRebuild\(ComWrapper<IScadIpcHatch\>, out TResultStatus\)

```csharp
public static void TryRebuild(this ComWrapper<IScadIpcHatch> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcHatch](SCADIPC.Model.IScadIpcHatch.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcHatchHelper_TrySetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcHatch__SCADAPI_Model_TScadApiHatchGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetGeometry\(ComWrapper<IScadIpcHatch\>, TScadApiHatchGeometry, out TResultStatus\)

```csharp
public static void TrySetGeometry(this ComWrapper<IScadIpcHatch> source, TScadApiHatchGeometry value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcHatch](SCADIPC.Model.IScadIpcHatch.md)\>

`value` [TScadApiHatchGeometry](SCADAPI.Model.TScadApiHatchGeometry.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

