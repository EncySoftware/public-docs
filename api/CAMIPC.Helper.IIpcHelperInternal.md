# <a id="CAMIPC_Helper_IIpcHelperInternal"></a> Interface IIpcHelperInternal

Namespace: [CAMIPC.Helper](CAMIPC.Helper.md)  
Assembly: CAMIPC.Helper.dll  

```csharp
[Guid("BD2A6470-E90D-49A6-A13F-1EFD464332A5")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IIpcHelperInternal
```

## Methods

### <a id="CAMIPC_Helper_IIpcHelperInternal_CreateApplicationInternal_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateApplicationInternal\(string, ref TExecuteContext\)

```csharp
ICamIpcApplication CreateApplicationInternal(string Args, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Args` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)

### <a id="CAMIPC_Helper_IIpcHelperInternal_KillApplicationInternal_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> KillApplicationInternal\(int, ref TExecuteContext\)

```csharp
void KillApplicationInternal(int ProcessId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ProcessId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

