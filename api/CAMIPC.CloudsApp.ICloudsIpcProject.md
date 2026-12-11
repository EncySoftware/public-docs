# <a id="CAMIPC_CloudsApp_ICloudsIpcProject"></a> Interface ICloudsIpcProject

Namespace: [CAMIPC.CloudsApp](CAMIPC.CloudsApp.md)  
Assembly: CAMIPC.CloudsApp.dll  

```csharp
[Guid("5D1F2506-CC5B-4168-ABC1-F1304CEA6E6D")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICloudsIpcProject
```

## Methods

### <a id="CAMIPC_CloudsApp_ICloudsIpcProject_SetHasNewMessages_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetHasNewMessages\(bool, ref TExecuteContext\)

```csharp
void SetHasNewMessages(bool HasNewMessages, ref TExecuteContext ExecuteContext)
```

#### Parameters

`HasNewMessages` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_CloudsApp_ICloudsIpcProject_SetIsOutdated_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetIsOutdated\(bool, ref TExecuteContext\)

```csharp
void SetIsOutdated(bool IsOutdated, ref TExecuteContext ExecuteContext)
```

#### Parameters

`IsOutdated` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_CloudsApp_ICloudsIpcProject_SetIsShared_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetIsShared\(bool, ref TExecuteContext\)

```csharp
void SetIsShared(bool IsShared, ref TExecuteContext ExecuteContext)
```

#### Parameters

`IsShared` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_CloudsApp_ICloudsIpcProject_SetLastUpdateTime_CAMIPC_CloudsApp__FILETIME_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetLastUpdateTime\(\_FILETIME, ref TExecuteContext\)

```csharp
void SetLastUpdateTime(_FILETIME LastUpdateTime, ref TExecuteContext ExecuteContext)
```

#### Parameters

`LastUpdateTime` [\_FILETIME](CAMIPC.CloudsApp.\_FILETIME.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_CloudsApp_ICloudsIpcProject_SetPid_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetPid\(int, ref TExecuteContext\)

```csharp
void SetPid(int Pid, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Pid` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

