# <a id="CAMIPC_Application_ICamIpcUserAccount"></a> Interface ICamIpcUserAccount

Namespace: [CAMIPC.Application](CAMIPC.Application.md)  
Assembly: CAMIPC.Application.dll  

```csharp
[Guid("703BAAAB-765D-4799-9203-0776FFD8EB46")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcUserAccount
```

## Methods

### <a id="CAMIPC_Application_ICamIpcUserAccount_GetAccessToken_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAccessToken\(bool, ref TExecuteContext\)

```csharp
string GetAccessToken(bool Renew, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Renew` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Application_ICamIpcUserAccount_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Application_ICamIpcUserAccount_GetLogin_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetLogin\(ref TExecuteContext\)

```csharp
string GetLogin(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Application_ICamIpcUserAccount_GetServerUrl_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetServerUrl\(ref TExecuteContext\)

```csharp
string GetServerUrl(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

