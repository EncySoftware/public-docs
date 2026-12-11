# <a id="CAMIPC_Libraries_ICamIpcThreadLibrary"></a> Interface ICamIpcThreadLibrary

Namespace: [CAMIPC.Libraries](CAMIPC.Libraries.md)  
Assembly: CAMIPC.Libraries.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("BF307F64-F037-4B64-B334-C23C69CCCC5C")]
public interface ICamIpcThreadLibrary
```

## Methods

### <a id="CAMIPC_Libraries_ICamIpcThreadLibrary_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Libraries_ICamIpcThreadLibrary_GetThreads_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetThreads\(ref TExecuteContext\)

```csharp
ICamIpcThreadIterator GetThreads(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcThreadIterator](CAMIPC.Libraries.ICamIpcThreadIterator.md)

