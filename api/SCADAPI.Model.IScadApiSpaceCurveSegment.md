# <a id="SCADAPI_Model_IScadApiSpaceCurveSegment"></a> Interface IScadApiSpaceCurveSegment

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("E3800651-05D1-4852-9533-F6B41BB46C04")]
public interface IScadApiSpaceCurveSegment
```

## Methods

### <a id="SCADAPI_Model_IScadApiSpaceCurveSegment_AddNode_System_Int64_System_Int64_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> AddNode\(long, long, int, out TResultStatus\)

```csharp
void AddNode(long PlaneId, long ObjectId, int PointIndex, out TResultStatus Status)
```

#### Parameters

`PlaneId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ObjectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`PointIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiSpaceCurveSegment_Clear_CAMAPI_ResultStatus_TResultStatus__"></a> Clear\(out TResultStatus\)

```csharp
void Clear(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiSpaceCurveSegment_GetCount_CAMAPI_ResultStatus_TResultStatus__"></a> GetCount\(out TResultStatus\)

```csharp
int GetCount(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_Model_IScadApiSpaceCurveSegment_GetNode_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetNode\(int, out TResultStatus\)

```csharp
TScadApiSpaceCurveNode GetNode(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiSpaceCurveNode](SCADAPI.Model.TScadApiSpaceCurveNode.md)

