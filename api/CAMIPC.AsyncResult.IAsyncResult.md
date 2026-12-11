# <a id="CAMIPC_AsyncResult_IAsyncResult"></a> Interface IAsyncResult

Namespace: [CAMIPC.AsyncResult](CAMIPC.AsyncResult.md)  
Assembly: CAMIPC.AsyncResult.dll  

```csharp
[Guid("6D6BDDCB-FB8D-4FE5-BB3D-78B59D839421")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IAsyncResult
```

## Methods

### <a id="CAMIPC_AsyncResult_IAsyncResult_GetResult_System_Int32_"></a> GetResult\(int\)

```csharp
object GetResult(int timeout)
```

#### Parameters

`timeout` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="CAMIPC_AsyncResult_IAsyncResult_GetResultStatus_System_Int32_"></a> GetResultStatus\(int\)

```csharp
TResultStatus GetResultStatus(int timeout)
```

#### Parameters

`timeout` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_AsyncResult_IAsyncResult_WaitFor_System_Int32_"></a> WaitFor\(int\)

```csharp
bool WaitFor(int timeout)
```

#### Parameters

`timeout` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

