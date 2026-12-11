# <a id="SCADAPI_Model_IScadApiLink"></a> Interface IScadApiLink

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[Guid("770A5628-65DE-425F-835B-0696EA6F54BE")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadApiLink
```

## Methods

### <a id="SCADAPI_Model_IScadApiLink_GetFirstId_CAMAPI_ResultStatus_TResultStatus__"></a> GetFirstId\(out TResultStatus\)

```csharp
long GetFirstId(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_Model_IScadApiLink_GetFirstPoint_CAMAPI_ResultStatus_TResultStatus__"></a> GetFirstPoint\(out TResultStatus\)

```csharp
int GetFirstPoint(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_Model_IScadApiLink_GetId_CAMAPI_ResultStatus_TResultStatus__"></a> GetId\(out TResultStatus\)

```csharp
long GetId(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_Model_IScadApiLink_GetKind_CAMAPI_ResultStatus_TResultStatus__"></a> GetKind\(out TResultStatus\)

```csharp
TScadApiLinkKind GetKind(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

### <a id="SCADAPI_Model_IScadApiLink_GetSecondId_CAMAPI_ResultStatus_TResultStatus__"></a> GetSecondId\(out TResultStatus\)

```csharp
long GetSecondId(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_Model_IScadApiLink_GetSecondPoint_CAMAPI_ResultStatus_TResultStatus__"></a> GetSecondPoint\(out TResultStatus\)

```csharp
int GetSecondPoint(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

