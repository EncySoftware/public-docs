# <a id="CAMAPI_DotnetHelper_UserAccountHelper"></a> Class UserAccountHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiUserAccount](CAMAPI.Application.ICamApiUserAccount.md)

```csharp
public static class UserAccountHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[UserAccountHelper](CAMAPI.DotnetHelper.UserAccountHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_UserAccountHelper_DisplayName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiUserAccount__"></a> DisplayName\(ComWrapper<ICamApiUserAccount\>\)

Name of the account to show the user, for example to greet the user by name; read from the 'name' claim of the
access token. Empty when CAM application is not signed in to an account, the token carries no name, or the
token could not be fetched (a server error or timeout) -- so a greeting falls back to no name instead of
failing. Gets the token first, so it may block for up to 15 seconds -- do not call it on a thread that must
stay responsive

```csharp
public static string DisplayName(this ComWrapper<ICamApiUserAccount> accountCom)
```

#### Parameters

`accountCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserAccount](CAMAPI.Application.ICamApiUserAccount.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UserAccountHelper_GetAccessToken_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiUserAccount__System_Boolean_"></a> GetAccessToken\(ComWrapper<ICamApiUserAccount\>, bool\)

Access token of the account; throws when CAM application is not signed in to an account or the server
gives no token. Renew asks the server for a new token, for example after the server refused the previous one;
a token received less than 10 seconds ago is given again. A failure is answered with the same error for 10
seconds without asking the server again

```csharp
public static string GetAccessToken(this ComWrapper<ICamApiUserAccount> accountCom, bool renew = false)
```

#### Parameters

`accountCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserAccount](CAMAPI.Application.ICamApiUserAccount.md)\>

`renew` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UserAccountHelper_Login_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiUserAccount__"></a> Login\(ComWrapper<ICamApiUserAccount\>\)

Login of the account; empty when CAM application is not signed in to an account or the server has not
confirmed the sign-in, for example offline. Throws when the account does not answer within 15 seconds

```csharp
public static string Login(this ComWrapper<ICamApiUserAccount> accountCom)
```

#### Parameters

`accountCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserAccount](CAMAPI.Application.ICamApiUserAccount.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UserAccountHelper_ServerUrl_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiUserAccount__"></a> ServerUrl\(ComWrapper<ICamApiUserAccount\>\)

Address of the server the account belongs to

```csharp
public static string ServerUrl(this ComWrapper<ICamApiUserAccount> accountCom)
```

#### Parameters

`accountCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserAccount](CAMAPI.Application.ICamApiUserAccount.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UserAccountHelper_TryGetAccessToken_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiUserAccount__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetAccessToken\(ComWrapper<ICamApiUserAccount\>, bool, out TResultStatus\)

Access token of the account; the reason why there is none goes to the status. Renew asks the server for a new
token, for example after the server refused the previous one; a token received less than 10 seconds ago is
given again. A failure is answered with the same error for 10 seconds without asking the server again

```csharp
public static string TryGetAccessToken(this ComWrapper<ICamApiUserAccount> accountCom, bool renew, out TResultStatus status)
```

#### Parameters

`accountCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserAccount](CAMAPI.Application.ICamApiUserAccount.md)\>

`renew` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

