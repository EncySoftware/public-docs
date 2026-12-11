# <a id="SCADAPI_Model_IScadApiSpaceCurveChain"></a> Interface IScadApiSpaceCurveChain

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[Guid("700F3617-141B-4FEE-B4BE-5E7FBF02E649")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadApiSpaceCurveChain
```

## Methods

### <a id="SCADAPI_Model_IScadApiSpaceCurveChain_AddSource_System_Int64_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> AddSource\(long, long, out TResultStatus\)

```csharp
void AddSource(long PlaneId, long ObjectId, out TResultStatus Status)
```

#### Parameters

`PlaneId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ObjectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiSpaceCurveChain_Clear_CAMAPI_ResultStatus_TResultStatus__"></a> Clear\(out TResultStatus\)

```csharp
void Clear(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiSpaceCurveChain_GetCount_CAMAPI_ResultStatus_TResultStatus__"></a> GetCount\(out TResultStatus\)

```csharp
int GetCount(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_Model_IScadApiSpaceCurveChain_GetSource_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetSource\(int, out TResultStatus\)

```csharp
TScadApiSpaceCurveSource GetSource(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiSpaceCurveSource](SCADAPI.Model.TScadApiSpaceCurveSource.md)

