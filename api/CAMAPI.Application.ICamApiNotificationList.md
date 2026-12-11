# <a id="CAMAPI_Application_ICamApiNotificationList"></a> Interface ICamApiNotificationList

Namespace: [CAMAPI.Application](CAMAPI.Application.md)  
Assembly: CAMAPI.Application.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("5B7266E7-DCD2-4FDA-83D3-056A5A0E5ECC")]
public interface ICamApiNotificationList
```

## Properties

### <a id="CAMAPI_Application_ICamApiNotificationList_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_Application_ICamApiNotificationList_GetItem_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetItem\(int, out TResultStatus\)

```csharp
ICamApiNotification GetItem(int Index, out TResultStatus ResultStatus)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiNotification](CAMAPI.Application.ICamApiNotification.md)

