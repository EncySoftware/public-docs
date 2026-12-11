# <a id="CAMIPC_Application_ICamIpcNotification"></a> Interface ICamIpcNotification

Namespace: [CAMIPC.Application](CAMIPC.Application.md)  
Assembly: CAMIPC.Application.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("EFEE0830-B4FE-40D0-BC3D-F706EF96320A")]
public interface ICamIpcNotification
```

## Methods

### <a id="CAMIPC_Application_ICamIpcNotification_GetBody_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetBody\(ref TExecuteContext\)

```csharp
string GetBody(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Application_ICamIpcNotification_GetBodyText_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetBodyText\(ref TExecuteContext\)

```csharp
string GetBodyText(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Application_ICamIpcNotification_GetCentered_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCentered\(ref TExecuteContext\)

```csharp
bool GetCentered(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Application_ICamIpcNotification_GetCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCount\(ref TExecuteContext\)

```csharp
int GetCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Application_ICamIpcNotification_GetEventType_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetEventType\(ref TExecuteContext\)

```csharp
TLogEventType GetEventType(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TLogEventType](CAMAPI.Logger.TLogEventType.md)

### <a id="CAMIPC_Application_ICamIpcNotification_GetHeader_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetHeader\(ref TExecuteContext\)

```csharp
string GetHeader(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Application_ICamIpcNotification_GetHeaderText_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetHeaderText\(ref TExecuteContext\)

```csharp
string GetHeaderText(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Application_ICamIpcNotification_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Application_ICamIpcNotification_GetKey_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetKey\(ref TExecuteContext\)

```csharp
int GetKey(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

