# <a id="CAMIPC_Libraries_ICamIpcLibraries"></a> Interface ICamIpcLibraries

Namespace: [CAMIPC.Libraries](CAMIPC.Libraries.md)  
Assembly: CAMIPC.Libraries.dll  

```csharp
[Guid("C2F8AF16-163D-4878-AF2D-A13F767D4C1C")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcLibraries
```

## Methods

### <a id="CAMIPC_Libraries_ICamIpcLibraries_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Libraries_ICamIpcLibraries_GetLibraries_CAMAPI_Libraries_TCamApiLibraryKind_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetLibraries\(TCamApiLibraryKind, ref TExecuteContext\)

```csharp
ICamIpcLibraryIterator GetLibraries(TCamApiLibraryKind Kind, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Kind` [TCamApiLibraryKind](CAMAPI.Libraries.TCamApiLibraryKind.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcLibraryIterator](CAMIPC.Libraries.ICamIpcLibraryIterator.md)

