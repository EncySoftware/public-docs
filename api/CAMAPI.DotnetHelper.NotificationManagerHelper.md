# <a id="CAMAPI_DotnetHelper_NotificationManagerHelper"></a> Class NotificationManagerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiNotificationManager](CAMAPI.Application.ICamApiNotificationManager.md)

```csharp
public static class NotificationManagerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[NotificationManagerHelper](CAMAPI.DotnetHelper.NotificationManagerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_NotificationManagerHelper_Add_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiNotificationManager__CAMAPI_Logger_TLogEventType_System_String_System_String_System_Boolean_"></a> Add\(ComWrapper<ICamApiNotificationManager\>, TLogEventType, string, string, bool\)

Show a notification to the user, as CAM application shows its own: a card in the corner of the 3D view, or in
the middle of it, and an item of the list under the bell. The same header and body as a notification in the
list raise its count and give it a new key. Throws, and nothing is shown, when both the header and the body
are empty

```csharp
public static int Add(this ComWrapper<ICamApiNotificationManager> managerCom, TLogEventType eventType, string header, string body, bool centered = false)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNotificationManager](CAMAPI.Application.ICamApiNotificationManager.md)\>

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

### <a id="CAMAPI_DotnetHelper_NotificationManagerHelper_GetByKey_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiNotificationManager__System_Int32_"></a> GetByKey\(ComWrapper<ICamApiNotificationManager\>, int\)

Notification with the key, as it is at the moment of the call. Throws when there is no notification with this
key: the key is unknown, the user has cleared the notification, or it came again and has a new key

```csharp
public static ComWrapper<ICamApiNotification> GetByKey(this ComWrapper<ICamApiNotificationManager> managerCom, int key)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNotificationManager](CAMAPI.Application.ICamApiNotificationManager.md)\>

`key` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNotification](CAMAPI.Application.ICamApiNotification.md)\>

### <a id="CAMAPI_DotnetHelper_NotificationManagerHelper_GetList_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiNotificationManager__"></a> GetList\(ComWrapper<ICamApiNotificationManager\>\)

Notifications at the moment of the call, in the order of their keys. Every call takes a new snapshot. Iterate
them with [EnumerateNotifications(ComWrapper\<ICamApiNotificationList\>)](CAMAPI.DotnetHelper.NotificationListHelper.md#CAMAPI_DotnetHelper_NotificationListHelper_EnumerateNotifications_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiNotificationList__)

```csharp
public static ComWrapper<ICamApiNotificationList> GetList(this ComWrapper<ICamApiNotificationManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNotificationManager](CAMAPI.Application.ICamApiNotificationManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNotificationList](CAMAPI.Application.ICamApiNotificationList.md)\>

### <a id="CAMAPI_DotnetHelper_NotificationManagerHelper_TryGetByKey_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiNotificationManager__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetByKey\(ComWrapper<ICamApiNotificationManager\>, int, out TResultStatus\)

Notification with the key, as it is at the moment of the call; returns null and the reason when there is no
notification with this key

```csharp
public static ComWrapper<ICamApiNotification>? TryGetByKey(this ComWrapper<ICamApiNotificationManager> managerCom, int key, out TResultStatus status)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNotificationManager](CAMAPI.Application.ICamApiNotificationManager.md)\>

`key` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNotification](CAMAPI.Application.ICamApiNotification.md)\>?

