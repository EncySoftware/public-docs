# <a id="CAMIPC_MachineKit_ICamIpcMachineKitComponentTypes"></a> Interface ICamIpcMachineKitComponentTypes

Namespace: [CAMIPC.MachineKit](CAMIPC.MachineKit.md)  
Assembly: CAMIPC.MachineKit.dll  

```csharp
[Guid("0B7E6A2C-3D14-4F6B-8A55-91C2E7D4B308")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMachineKitComponentTypes
```

## Properties

### <a id="CAMIPC_MachineKit_ICamIpcMachineKitComponentTypes_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_MachineKit_ICamIpcMachineKitComponentTypes_Get_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> Get\(int, ref TExecuteContext\)

```csharp
TMachineKitComponentType Get(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKitComponentTypes_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

