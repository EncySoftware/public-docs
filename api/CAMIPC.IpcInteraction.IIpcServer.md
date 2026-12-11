# <a id="CAMIPC_IpcInteraction_IIpcServer"></a> Interface IIpcServer

Namespace: [CAMIPC.IpcInteraction](CAMIPC.IpcInteraction.md)  
Assembly: CAMIPC.IpcInteraction.dll  

```csharp
[Guid("D7363E4E-8767-4DDE-971F-66D3B831F7C7")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IIpcServer
```

## Properties

### <a id="CAMIPC_IpcInteraction_IIpcServer_Active"></a> Active

```csharp
bool Active { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_IpcInteraction_IIpcServer_Port"></a> Port

```csharp
int Port { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_IpcInteraction_IIpcServer_RequestsHandler"></a> RequestsHandler

```csharp
IRequestsHandler RequestsHandler { get; }
```

#### Property Value

 [IRequestsHandler](CAMIPC.IpcInteraction.IRequestsHandler.md)

## Methods

### <a id="CAMIPC_IpcInteraction_IIpcServer_GetWrapper_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetWrapper\(string, out TResultStatus\)

```csharp
IWrapperBase GetWrapper(string WrapperId, out TResultStatus ResultStatus)
```

#### Parameters

`WrapperId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IWrapperBase](CAMAPI.ResultStatus.IWrapperBase.md)

### <a id="CAMIPC_IpcInteraction_IIpcServer_RegisterProjectWrapper_CAMAPI_ResultStatus_IWrapperBase_CAMAPI_ResultStatus_TResultStatus__"></a> RegisterProjectWrapper\(IWrapperBase, out TResultStatus\)

```csharp
void RegisterProjectWrapper(IWrapperBase wrapper, out TResultStatus ResultStatus)
```

#### Parameters

`wrapper` [IWrapperBase](CAMAPI.ResultStatus.IWrapperBase.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_IpcInteraction_IIpcServer_RegisterWrapper_CAMAPI_ResultStatus_IWrapperBase_CAMAPI_ResultStatus_TResultStatus__"></a> RegisterWrapper\(IWrapperBase, out TResultStatus\)

```csharp
void RegisterWrapper(IWrapperBase wrapper, out TResultStatus ResultStatus)
```

#### Parameters

`wrapper` [IWrapperBase](CAMAPI.ResultStatus.IWrapperBase.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_IpcInteraction_IIpcServer_ReleaseProjectWrappers"></a> ReleaseProjectWrappers\(\)

```csharp
void ReleaseProjectWrappers()
```

### <a id="CAMIPC_IpcInteraction_IIpcServer_Start_System_Int32_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> Start\(int, int, out TResultStatus\)

```csharp
int Start(int MinPort, int MaxPort, out TResultStatus ResultStatus)
```

#### Parameters

`MinPort` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`MaxPort` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_IpcInteraction_IIpcServer_Stop_CAMAPI_ResultStatus_TResultStatus__"></a> Stop\(out TResultStatus\)

```csharp
void Stop(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_IpcInteraction_IIpcServer_UnregisterWrapper_System_String_"></a> UnregisterWrapper\(string\)

```csharp
void UnregisterWrapper(string WrapperId)
```

#### Parameters

`WrapperId` [string](https://learn.microsoft.com/dotnet/api/system.string)

