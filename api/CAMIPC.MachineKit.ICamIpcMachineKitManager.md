# <a id="CAMIPC_MachineKit_ICamIpcMachineKitManager"></a> Interface ICamIpcMachineKitManager

Namespace: [CAMIPC.MachineKit](CAMIPC.MachineKit.md)  
Assembly: CAMIPC.MachineKit.dll  

```csharp
[Guid("9E2B5F48-6C07-4D3A-A1F9-38D7C0E4B562")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMachineKitManager
```

## Methods

### <a id="CAMIPC_MachineKit_ICamIpcMachineKitManager_CreateKit_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateKit\(string, ref TExecuteContext\)

```csharp
ICamIpcMachineKit CreateKit(string FileName, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKitManager_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKitManager_GetSupportedComponentTypes_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSupportedComponentTypes\(ref TExecuteContext\)

```csharp
ICamIpcMachineKitComponentTypes GetSupportedComponentTypes(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMachineKitComponentTypes](CAMIPC.MachineKit.ICamIpcMachineKitComponentTypes.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKitManager_GetSupportedConnectionTypes_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSupportedConnectionTypes\(ref TExecuteContext\)

```csharp
ICamIpcMachineKitConnectionTypes GetSupportedConnectionTypes(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMachineKitConnectionTypes](CAMIPC.MachineKit.ICamIpcMachineKitConnectionTypes.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKitManager_OpenKit_System_String_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> OpenKit\(string, bool, ref TExecuteContext\)

```csharp
ICamIpcMachineKit OpenKit(string FileName, bool ReadOnly, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ReadOnly` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMachineKit](CAMIPC.MachineKit.ICamIpcMachineKit.md)

