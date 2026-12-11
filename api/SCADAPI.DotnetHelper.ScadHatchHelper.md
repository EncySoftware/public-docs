# <a id="SCADAPI_DotnetHelper_ScadHatchHelper"></a> Class ScadHatchHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Native hatch data, mutations and model-epoch lifetime.

```csharp
public static class ScadHatchHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadHatchHelper](SCADAPI.DotnetHelper.ScadHatchHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadHatchHelper_GetBoundaryId_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiHatch__System_Int32_"></a> GetBoundaryId\(ComWrapper<IScadApiHatch\>, int\)

Read a native boundary object ID by zero-based index; boundaries remain external objects.

```csharp
public static long GetBoundaryId(this ComWrapper<IScadApiHatch> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiHatch](SCADAPI.Model.IScadApiHatch.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadHatchHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiHatch__"></a> GetInfo\(ComWrapper<IScadApiHatch\>\)

Read native seed, radians, spacing and counts. Segments are copied render data, not owned objects.

```csharp
public static TScadApiHatchInfo GetInfo(this ComWrapper<IScadApiHatch> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiHatch](SCADAPI.Model.IScadApiHatch.md)\>

#### Returns

 [TScadApiHatchInfo](SCADAPI.Model.TScadApiHatchInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadHatchHelper_GetSegment_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiHatch__System_Int32_"></a> GetSegment\(ComWrapper<IScadApiHatch\>, int\)

Read a copied hatch segment by zero-based index.

```csharp
public static TScadApiHatchSegment GetSegment(this ComWrapper<IScadApiHatch> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiHatch](SCADAPI.Model.IScadApiHatch.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TScadApiHatchSegment](SCADAPI.Model.TScadApiHatchSegment.md)

### <a id="SCADAPI_DotnetHelper_ScadHatchHelper_Rebuild_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiHatch__"></a> Rebuild\(ComWrapper<IScadApiHatch\>\)

Explicitly recompute the native hatch in its plane. Does not accept export or publish CAM. An unchanged result preserves Redo.

```csharp
public static void Rebuild(this ComWrapper<IScadApiHatch> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiHatch](SCADAPI.Model.IScadApiHatch.md)\>

### <a id="SCADAPI_DotnetHelper_ScadHatchHelper_SetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiHatch__SCADAPI_Model_TScadApiHatchGeometry_"></a> SetGeometry\(ComWrapper<IScadApiHatch\>, TScadApiHatchGeometry\)

Find the visible snap-enabled boundary from the seed and rebuild with native algorithms. One Undo; exact no-op preserves Redo. Step is in model units.

```csharp
public static void SetGeometry(this ComWrapper<IScadApiHatch> source, TScadApiHatchGeometry value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiHatch](SCADAPI.Model.IScadApiHatch.md)\>

`value` [TScadApiHatchGeometry](SCADAPI.Model.TScadApiHatchGeometry.md)

### <a id="SCADAPI_DotnetHelper_ScadHatchHelper_TryGetBoundaryId_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiHatch__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetBoundaryId\(ComWrapper<IScadApiHatch\>, int, out TResultStatus\)

```csharp
public static long TryGetBoundaryId(this ComWrapper<IScadApiHatch> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiHatch](SCADAPI.Model.IScadApiHatch.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadHatchHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiHatch__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadApiHatch\>, out TResultStatus\)

```csharp
public static TScadApiHatchInfo TryGetInfo(this ComWrapper<IScadApiHatch> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiHatch](SCADAPI.Model.IScadApiHatch.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiHatchInfo](SCADAPI.Model.TScadApiHatchInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadHatchHelper_TryGetSegment_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiHatch__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSegment\(ComWrapper<IScadApiHatch\>, int, out TResultStatus\)

```csharp
public static TScadApiHatchSegment TryGetSegment(this ComWrapper<IScadApiHatch> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiHatch](SCADAPI.Model.IScadApiHatch.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiHatchSegment](SCADAPI.Model.TScadApiHatchSegment.md)

### <a id="SCADAPI_DotnetHelper_ScadHatchHelper_TryRebuild_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiHatch__CAMAPI_ResultStatus_TResultStatus__"></a> TryRebuild\(ComWrapper<IScadApiHatch\>, out TResultStatus\)

```csharp
public static void TryRebuild(this ComWrapper<IScadApiHatch> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiHatch](SCADAPI.Model.IScadApiHatch.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadHatchHelper_TrySetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiHatch__SCADAPI_Model_TScadApiHatchGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetGeometry\(ComWrapper<IScadApiHatch\>, TScadApiHatchGeometry, out TResultStatus\)

```csharp
public static void TrySetGeometry(this ComWrapper<IScadApiHatch> source, TScadApiHatchGeometry value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiHatch](SCADAPI.Model.IScadApiHatch.md)\>

`value` [TScadApiHatchGeometry](SCADAPI.Model.TScadApiHatchGeometry.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

