# <a id="CAMIPC_ExtensionManager_IIpcExtensionLibraryBuilder"></a> Interface IIpcExtensionLibraryBuilder

Namespace: [CAMIPC.ExtensionManager](CAMIPC.ExtensionManager.md)  
Assembly: CAMIPC.ExtensionManager.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("86F125F6-26C7-45E3-8FEE-BC7BEC4300F7")]
public interface IIpcExtensionLibraryBuilder
```

## Methods

### <a id="CAMIPC_ExtensionManager_IIpcExtensionLibraryBuilder_CreateBuilder_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateBuilder\(ref TExecuteContext\)

```csharp
ICamIpcExtensionLibraryBuilder CreateBuilder(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcExtensionLibraryBuilder](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuilder.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionLibraryBuilder_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

