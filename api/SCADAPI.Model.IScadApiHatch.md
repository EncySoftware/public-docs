# <a id="SCADAPI_Model_IScadApiHatch"></a> Interface IScadApiHatch

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[Guid("935AF0ED-F099-4A22-8565-8FEBBD55D132")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadApiHatch
```

## Methods

### <a id="SCADAPI_Model_IScadApiHatch_GetBoundaryId_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetBoundaryId\(int, out TResultStatus\)

```csharp
long GetBoundaryId(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_Model_IScadApiHatch_GetInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetInfo\(out TResultStatus\)

```csharp
TScadApiHatchInfo GetInfo(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiHatchInfo](SCADAPI.Model.TScadApiHatchInfo.md)

### <a id="SCADAPI_Model_IScadApiHatch_GetSegment_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetSegment\(int, out TResultStatus\)

```csharp
TScadApiHatchSegment GetSegment(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiHatchSegment](SCADAPI.Model.TScadApiHatchSegment.md)

### <a id="SCADAPI_Model_IScadApiHatch_Rebuild_CAMAPI_ResultStatus_TResultStatus__"></a> Rebuild\(out TResultStatus\)

```csharp
void Rebuild(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiHatch_SetGeometry_SCADAPI_Model_TScadApiHatchGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> SetGeometry\(TScadApiHatchGeometry, out TResultStatus\)

```csharp
void SetGeometry(TScadApiHatchGeometry Value, out TResultStatus Status)
```

#### Parameters

`Value` [TScadApiHatchGeometry](SCADAPI.Model.TScadApiHatchGeometry.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

