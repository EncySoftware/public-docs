# <a id="CAMAPI_DotnetHelper_NotificationHelper"></a> Class NotificationHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiNotification](CAMAPI.Application.ICamApiNotification.md)

```csharp
public static class NotificationHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[NotificationHelper](CAMAPI.DotnetHelper.NotificationHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_NotificationHelper_Body_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiNotification__"></a> Body\(ComWrapper<ICamApiNotification\>\)

Body as it was given, with its markup

```csharp
public static string Body(this ComWrapper<ICamApiNotification> notificationCom)
```

#### Parameters

`notificationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNotification](CAMAPI.Application.ICamApiNotification.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_NotificationHelper_BodyText_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiNotification__"></a> BodyText\(ComWrapper<ICamApiNotification\>\)

Body without markup, its paragraphs separated by a line feed

```csharp
public static string BodyText(this ComWrapper<ICamApiNotification> notificationCom)
```

#### Parameters

`notificationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNotification](CAMAPI.Application.ICamApiNotification.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_NotificationHelper_Centered_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiNotification__"></a> Centered\(ComWrapper<ICamApiNotification\>\)

The notification is shown in the middle of the 3D view, not as a card

```csharp
public static bool Centered(this ComWrapper<ICamApiNotification> notificationCom)
```

#### Parameters

`notificationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNotification](CAMAPI.Application.ICamApiNotification.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_NotificationHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiNotification__"></a> Count\(ComWrapper<ICamApiNotification\>\)

How many times the notification with the same header and body has come

```csharp
public static int Count(this ComWrapper<ICamApiNotification> notificationCom)
```

#### Parameters

`notificationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNotification](CAMAPI.Application.ICamApiNotification.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_NotificationHelper_EventType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiNotification__"></a> EventType\(ComWrapper<ICamApiNotification\>\)

Kind of the notification

```csharp
public static TLogEventType EventType(this ComWrapper<ICamApiNotification> notificationCom)
```

#### Parameters

`notificationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNotification](CAMAPI.Application.ICamApiNotification.md)\>

#### Returns

 [TLogEventType](CAMAPI.Logger.TLogEventType.md)

### <a id="CAMAPI_DotnetHelper_NotificationHelper_Header_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiNotification__"></a> Header\(ComWrapper<ICamApiNotification\>\)

Header as it was given, with its markup

```csharp
public static string Header(this ComWrapper<ICamApiNotification> notificationCom)
```

#### Parameters

`notificationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNotification](CAMAPI.Application.ICamApiNotification.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_NotificationHelper_HeaderText_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiNotification__"></a> HeaderText\(ComWrapper<ICamApiNotification\>\)

Header without markup, its paragraphs separated by a line feed

```csharp
public static string HeaderText(this ComWrapper<ICamApiNotification> notificationCom)
```

#### Parameters

`notificationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNotification](CAMAPI.Application.ICamApiNotification.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_NotificationHelper_Key_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiNotification__"></a> Key\(ComWrapper<ICamApiNotification\>\)

Key of the notification. Every notification gets a key greater than the keys before it, a repeated one too:
the notifications that came after an action have keys greater than the greatest key before it

```csharp
public static int Key(this ComWrapper<ICamApiNotification> notificationCom)
```

#### Parameters

`notificationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNotification](CAMAPI.Application.ICamApiNotification.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

