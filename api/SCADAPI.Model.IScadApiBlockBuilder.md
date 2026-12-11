# <a id="SCADAPI_Model_IScadApiBlockBuilder"></a> Interface IScadApiBlockBuilder

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[Guid("7763A100-1285-4A69-ACF6-9CD0C2A26335")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadApiBlockBuilder
```

## Methods

### <a id="SCADAPI_Model_IScadApiBlockBuilder_AddObject_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> AddObject\(long, out TResultStatus\)

```csharp
void AddObject(long Id, out TResultStatus Status)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiBlockBuilder_Clear_CAMAPI_ResultStatus_TResultStatus__"></a> Clear\(out TResultStatus\)

```csharp
void Clear(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiBlockBuilder_GetCount_CAMAPI_ResultStatus_TResultStatus__"></a> GetCount\(out TResultStatus\)

```csharp
int GetCount(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_Model_IScadApiBlockBuilder_GetObjectId_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetObjectId\(int, out TResultStatus\)

```csharp
long GetObjectId(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

