# <a id="CAMIPC_DotnetHelper_NotificationManagerHelper"></a> Class NotificationManagerHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcNotificationManager](CAMIPC.Application.ICamIpcNotificationManager.md)

```csharp
public static class NotificationManagerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[NotificationManagerHelper](CAMIPC.DotnetHelper.NotificationManagerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_NotificationManagerHelper_Add_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcNotificationManager__CAMAPI_Logger_TLogEventType_System_String_System_String_System_Boolean_"></a> Add\(ComWrapper<ICamIpcNotificationManager\>, TLogEventType, string, string, bool\)

Show a notification to the user, as CAM application shows its own. The same header and body as a notification
in the list raise its count and give it a new key. Throws, and nothing is shown, when both the header and the
body are empty

```csharp
public static int Add(this ComWrapper<ICamIpcNotificationManager> managerCom, TLogEventType eventType, string header, string body, bool centered = false)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNotificationManager](CAMIPC.Application.ICamIpcNotificationManager.md)\>

Manager of the notifications

`eventType` [TLogEventType](CAMAPI.Logger.TLogEventType.md)

Kind of the notification

`header` [string](https://learn.microsoft.com/dotnet/api/system.string)

Header, with the markup of the notifications

`body` [string](https://learn.microsoft.com/dotnet/api/system.string)

Body, with the markup of the notifications

`centered` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

True shows the notification in the middle of the 3D view, False as a card

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

Key of the notification

### <a id="CAMIPC_DotnetHelper_NotificationManagerHelper_GetByKey_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcNotificationManager__System_Int32_"></a> GetByKey\(ComWrapper<ICamIpcNotificationManager\>, int\)

Notification with the key, as it is at the moment of the call. Throws when there is no notification with this
key: the key is unknown, the user has cleared the notification, or it came again and has a new key

```csharp
public static ComWrapper<ICamIpcNotification> GetByKey(this ComWrapper<ICamIpcNotificationManager> managerCom, int key)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNotificationManager](CAMIPC.Application.ICamIpcNotificationManager.md)\>

`key` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNotification](CAMIPC.Application.ICamIpcNotification.md)\>

### <a id="CAMIPC_DotnetHelper_NotificationManagerHelper_GetList_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcNotificationManager__"></a> GetList\(ComWrapper<ICamIpcNotificationManager\>\)

Notifications at the moment of the call, in the order of their keys. Every call takes a new snapshot. Iterate
them with [EnumerateNotifications(ComWrapper\<ICamIpcNotificationList\>)](CAMIPC.DotnetHelper.NotificationListHelper.md#CAMIPC_DotnetHelper_NotificationListHelper_EnumerateNotifications_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcNotificationList__)

```csharp
public static ComWrapper<ICamIpcNotificationList> GetList(this ComWrapper<ICamIpcNotificationManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNotificationManager](CAMIPC.Application.ICamIpcNotificationManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNotificationList](CAMIPC.Application.ICamIpcNotificationList.md)\>

### <a id="CAMIPC_DotnetHelper_NotificationManagerHelper_TryGetByKey_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcNotificationManager__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetByKey\(ComWrapper<ICamIpcNotificationManager\>, int, out TResultStatus\)

Notification with the key, as it is at the moment of the call; returns null and the reason when there is no
notification with this key

```csharp
public static ComWrapper<ICamIpcNotification>? TryGetByKey(this ComWrapper<ICamIpcNotificationManager> managerCom, int key, out TResultStatus status)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNotificationManager](CAMIPC.Application.ICamIpcNotificationManager.md)\>

`key` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNotification](CAMIPC.Application.ICamIpcNotification.md)\>?

