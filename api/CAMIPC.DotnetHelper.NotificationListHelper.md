# <a id="CAMIPC_DotnetHelper_NotificationListHelper"></a> Class NotificationListHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcNotificationList](CAMIPC.Application.ICamIpcNotificationList.md)

```csharp
public static class NotificationListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[NotificationListHelper](CAMIPC.DotnetHelper.NotificationListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_NotificationListHelper_EnumerateNotifications_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcNotificationList__"></a> EnumerateNotifications\(ComWrapper<ICamIpcNotificationList\>\)

Iterates over all notifications in the order of their keys.
Each item is disposed by the enumerator after the caller's loop body — do not dispose manually.

```csharp
public static IEnumerable<ComWrapper<ICamIpcNotification>> EnumerateNotifications(this ComWrapper<ICamIpcNotificationList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNotificationList](CAMIPC.Application.ICamIpcNotificationList.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNotification](CAMIPC.Application.ICamIpcNotification.md)\>\>

### <a id="CAMIPC_DotnetHelper_NotificationListHelper_GetCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcNotificationList__"></a> GetCount\(ComWrapper<ICamIpcNotificationList\>\)

Number of notifications

```csharp
public static int GetCount(this ComWrapper<ICamIpcNotificationList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNotificationList](CAMIPC.Application.ICamIpcNotificationList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_NotificationListHelper_GetItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcNotificationList__System_Int32_"></a> GetItem\(ComWrapper<ICamIpcNotificationList\>, int\)

Notification by its index from 0, in the order of their keys

```csharp
public static ComWrapper<ICamIpcNotification> GetItem(this ComWrapper<ICamIpcNotificationList> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNotificationList](CAMIPC.Application.ICamIpcNotificationList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNotification](CAMIPC.Application.ICamIpcNotification.md)\>

### <a id="CAMIPC_DotnetHelper_NotificationListHelper_TryGetItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcNotificationList__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetItem\(ComWrapper<ICamIpcNotificationList\>, int, out TResultStatus\)

Notification by its index from 0, in the order of their keys; returns null and the reason when the list has
no notification with this index

```csharp
public static ComWrapper<ICamIpcNotification>? TryGetItem(this ComWrapper<ICamIpcNotificationList> listCom, int index, out TResultStatus status)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNotificationList](CAMIPC.Application.ICamIpcNotificationList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNotification](CAMIPC.Application.ICamIpcNotification.md)\>?

