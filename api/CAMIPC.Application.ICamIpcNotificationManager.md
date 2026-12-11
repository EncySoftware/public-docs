# <a id="CAMIPC_Application_ICamIpcNotificationManager"></a> Interface ICamIpcNotificationManager

Namespace: [CAMIPC.Application](CAMIPC.Application.md)  
Assembly: CAMIPC.Application.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("094AD268-AA97-45EC-A2D8-D582BDF2F465")]
public interface ICamIpcNotificationManager
```

## Methods

### <a id="CAMIPC_Application_ICamIpcNotificationManager_Add_CAMAPI_Logger_TLogEventType_System_String_System_String_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> Add\(TLogEventType, string, string, bool, ref TExecuteContext\)

```csharp
int Add(TLogEventType EventType, string Header, string Body, bool Centered, ref TExecuteContext ExecuteContext)
```

#### Parameters

`EventType` [TLogEventType](CAMAPI.Logger.TLogEventType.md)

`Header` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Body` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Centered` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Application_ICamIpcNotificationManager_GetByKey_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetByKey\(int, ref TExecuteContext\)

```csharp
ICamIpcNotification GetByKey(int Key, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Key` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcNotification](CAMIPC.Application.ICamIpcNotification.md)

### <a id="CAMIPC_Application_ICamIpcNotificationManager_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Application_ICamIpcNotificationManager_GetList_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetList\(ref TExecuteContext\)

```csharp
ICamIpcNotificationList GetList(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcNotificationList](CAMIPC.Application.ICamIpcNotificationList.md)

