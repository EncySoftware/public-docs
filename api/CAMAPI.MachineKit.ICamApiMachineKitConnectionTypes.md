# <a id="CAMAPI_MachineKit_ICamApiMachineKitConnectionTypes"></a> Interface ICamApiMachineKitConnectionTypes

Namespace: [CAMAPI.MachineKit](CAMAPI.MachineKit.md)  
Assembly: CAMAPI.MachineKit.dll  

```csharp
[Guid("1F63D80F-9C79-4F17-9A95-2F2B5B4E5A6D")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiMachineKitConnectionTypes
```

## Properties

### <a id="CAMAPI_MachineKit_ICamApiMachineKitConnectionTypes_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_MachineKit_ICamApiMachineKitConnectionTypes_Get_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> Get\(int, out TResultStatus\)

```csharp
TMachineKitConnectionType Get(int Index, out TResultStatus ResultStatus)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TMachineKitConnectionType](CAMAPI.MachineKit.TMachineKitConnectionType.md)

