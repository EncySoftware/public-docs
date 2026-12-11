# <a id="CAMIPC_AsyncResult_IAsyncAnswersListener"></a> Interface IAsyncAnswersListener

Namespace: [CAMIPC.AsyncResult](CAMIPC.AsyncResult.md)  
Assembly: CAMIPC.AsyncResult.dll  

```csharp
[Guid("D30688CE-378C-4F0A-B8BB-32AD85628979")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IAsyncAnswersListener
```

## Properties

### <a id="CAMIPC_AsyncResult_IAsyncAnswersListener_Port"></a> Port

```csharp
int Port { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_AsyncResult_IAsyncAnswersListener_GetResult_System_Int32_System_Int32_System_String__"></a> GetResult\(int, int, out string\)

```csharp
bool GetResult(int messageId, int timeout, out string ret)
```

#### Parameters

`messageId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`timeout` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

