# <a id="CAMAPI_Application_ICamApiNotificationManager"></a> Interface ICamApiNotificationManager

Namespace: [CAMAPI.Application](CAMAPI.Application.md)  
Assembly: CAMAPI.Application.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("A86007C9-C473-4136-993F-9FFB4907D9C3")]
public interface ICamApiNotificationManager
```

## Methods

### <a id="CAMAPI_Application_ICamApiNotificationManager_Add_CAMAPI_Logger_TLogEventType_System_String_System_String_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> Add\(TLogEventType, string, string, bool, out TResultStatus\)

```csharp
int Add(TLogEventType EventType, string Header, string Body, bool Centered, out TResultStatus ResultStatus)
```

#### Parameters

`EventType` [TLogEventType](CAMAPI.Logger.TLogEventType.md)

`Header` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Body` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Centered` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Application_ICamApiNotificationManager_GetByKey_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetByKey\(int, out TResultStatus\)

```csharp
ICamApiNotification GetByKey(int Key, out TResultStatus ResultStatus)
```

#### Parameters

`Key` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiNotification](CAMAPI.Application.ICamApiNotification.md)

### <a id="CAMAPI_Application_ICamApiNotificationManager_GetList_CAMAPI_ResultStatus_TResultStatus__"></a> GetList\(out TResultStatus\)

```csharp
ICamApiNotificationList GetList(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiNotificationList](CAMAPI.Application.ICamApiNotificationList.md)

