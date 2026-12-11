# <a id="CAMAPI_MachineKit_ICamApiMachineKitComponentTypes"></a> Interface ICamApiMachineKitComponentTypes

Namespace: [CAMAPI.MachineKit](CAMAPI.MachineKit.md)  
Assembly: CAMAPI.MachineKit.dll  

```csharp
[Guid("6C51C857-58C7-40E3-96F0-CC1ECE6D9296")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiMachineKitComponentTypes
```

## Properties

### <a id="CAMAPI_MachineKit_ICamApiMachineKitComponentTypes_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_MachineKit_ICamApiMachineKitComponentTypes_Get_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> Get\(int, out TResultStatus\)

```csharp
TMachineKitComponentType Get(int Index, out TResultStatus ResultStatus)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TMachineKitComponentType](CAMAPI.MachineKit.TMachineKitComponentType.md)

