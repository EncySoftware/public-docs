# <a id="CAMIPC_DotnetHelper_NotificationHelper"></a> Class NotificationHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcNotification](CAMIPC.Application.ICamIpcNotification.md)

```csharp
public static class NotificationHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[NotificationHelper](CAMIPC.DotnetHelper.NotificationHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_NotificationHelper_GetBody_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcNotification__"></a> GetBody\(ComWrapper<ICamIpcNotification\>\)

Body as it was given, with its markup

```csharp
public static string GetBody(this ComWrapper<ICamIpcNotification> notificationCom)
```

#### Parameters

`notificationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNotification](CAMIPC.Application.ICamIpcNotification.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_NotificationHelper_GetBodyText_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcNotification__"></a> GetBodyText\(ComWrapper<ICamIpcNotification\>\)

Body without markup, its paragraphs separated by a line feed

```csharp
public static string GetBodyText(this ComWrapper<ICamIpcNotification> notificationCom)
```

#### Parameters

`notificationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNotification](CAMIPC.Application.ICamIpcNotification.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_NotificationHelper_GetCentered_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcNotification__"></a> GetCentered\(ComWrapper<ICamIpcNotification\>\)

The notification is shown in the middle of the 3D view, not as a card

```csharp
public static bool GetCentered(this ComWrapper<ICamIpcNotification> notificationCom)
```

#### Parameters

`notificationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNotification](CAMIPC.Application.ICamIpcNotification.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_NotificationHelper_GetCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcNotification__"></a> GetCount\(ComWrapper<ICamIpcNotification\>\)

How many times the notification with the same header and body has come

```csharp
public static int GetCount(this ComWrapper<ICamIpcNotification> notificationCom)
```

#### Parameters

`notificationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNotification](CAMIPC.Application.ICamIpcNotification.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_NotificationHelper_GetEventType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcNotification__"></a> GetEventType\(ComWrapper<ICamIpcNotification\>\)

Kind of the notification

```csharp
public static TLogEventType GetEventType(this ComWrapper<ICamIpcNotification> notificationCom)
```

#### Parameters

`notificationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNotification](CAMIPC.Application.ICamIpcNotification.md)\>

#### Returns

 [TLogEventType](CAMAPI.Logger.TLogEventType.md)

### <a id="CAMIPC_DotnetHelper_NotificationHelper_GetHeader_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcNotification__"></a> GetHeader\(ComWrapper<ICamIpcNotification\>\)

Header as it was given, with its markup

```csharp
public static string GetHeader(this ComWrapper<ICamIpcNotification> notificationCom)
```

#### Parameters

`notificationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNotification](CAMIPC.Application.ICamIpcNotification.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_NotificationHelper_GetHeaderText_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcNotification__"></a> GetHeaderText\(ComWrapper<ICamIpcNotification\>\)

Header without markup, its paragraphs separated by a line feed

```csharp
public static string GetHeaderText(this ComWrapper<ICamIpcNotification> notificationCom)
```

#### Parameters

`notificationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNotification](CAMIPC.Application.ICamIpcNotification.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_NotificationHelper_GetKey_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcNotification__"></a> GetKey\(ComWrapper<ICamIpcNotification\>\)

Key of the notification. Every notification gets a key greater than the keys before it, a repeated one too:
the notifications that came after an action have keys greater than the greatest key before it

```csharp
public static int GetKey(this ComWrapper<ICamIpcNotification> notificationCom)
```

#### Parameters

`notificationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNotification](CAMIPC.Application.ICamIpcNotification.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

