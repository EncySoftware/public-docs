# <a id="CAMIPC_MachineKit_ICamIpcMachineKitConnectionTypes"></a> Interface ICamIpcMachineKitConnectionTypes

Namespace: [CAMIPC.MachineKit](CAMIPC.MachineKit.md)  
Assembly: CAMIPC.MachineKit.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("6A3F9D27-81C5-4E0B-B7D2-4C58E1A6F093")]
public interface ICamIpcMachineKitConnectionTypes
```

## Properties

### <a id="CAMIPC_MachineKit_ICamIpcMachineKitConnectionTypes_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_MachineKit_ICamIpcMachineKitConnectionTypes_Get_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> Get\(int, ref TExecuteContext\)

```csharp
TMachineKitConnectionType Get(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TMachineKitConnectionType](CAMAPI.MachineKit.TMachineKitConnectionType.md)

### <a id="CAMIPC_MachineKit_ICamIpcMachineKitConnectionTypes_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

