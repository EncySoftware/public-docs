# <a id="CAMAPI_DotnetHelper_NotificationListHelper"></a> Class NotificationListHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiNotificationList](CAMAPI.Application.ICamApiNotificationList.md)

```csharp
public static class NotificationListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[NotificationListHelper](CAMAPI.DotnetHelper.NotificationListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_NotificationListHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiNotificationList__"></a> Count\(ComWrapper<ICamApiNotificationList\>\)

Number of notifications

```csharp
public static int Count(this ComWrapper<ICamApiNotificationList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNotificationList](CAMAPI.Application.ICamApiNotificationList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_NotificationListHelper_EnumerateNotifications_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiNotificationList__"></a> EnumerateNotifications\(ComWrapper<ICamApiNotificationList\>\)

Iterates over all notifications in the order of their keys.
Each item is disposed by the enumerator after the caller's loop body — do not dispose manually.

```csharp
public static IEnumerable<ComWrapper<ICamApiNotification>> EnumerateNotifications(this ComWrapper<ICamApiNotificationList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNotificationList](CAMAPI.Application.ICamApiNotificationList.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNotification](CAMAPI.Application.ICamApiNotification.md)\>\>

### <a id="CAMAPI_DotnetHelper_NotificationListHelper_GetItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiNotificationList__System_Int32_"></a> GetItem\(ComWrapper<ICamApiNotificationList\>, int\)

Notification by its index from 0, in the order of their keys. Throws when the list has no notification with
this index

```csharp
public static ComWrapper<ICamApiNotification> GetItem(this ComWrapper<ICamApiNotificationList> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNotificationList](CAMAPI.Application.ICamApiNotificationList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNotification](CAMAPI.Application.ICamApiNotification.md)\>

### <a id="CAMAPI_DotnetHelper_NotificationListHelper_TryGetItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiNotificationList__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetItem\(ComWrapper<ICamApiNotificationList\>, int, out TResultStatus\)

Notification by its index from 0, in the order of their keys; returns null and the reason when the list has
no notification with this index

```csharp
public static ComWrapper<ICamApiNotification>? TryGetItem(this ComWrapper<ICamApiNotificationList> listCom, int index, out TResultStatus status)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNotificationList](CAMAPI.Application.ICamApiNotificationList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNotification](CAMAPI.Application.ICamApiNotification.md)\>?

