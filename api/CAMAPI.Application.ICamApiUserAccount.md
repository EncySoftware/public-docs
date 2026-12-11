# <a id="CAMAPI_Application_ICamApiUserAccount"></a> Interface ICamApiUserAccount

Namespace: [CAMAPI.Application](CAMAPI.Application.md)  
Assembly: CAMAPI.Application.dll  

```csharp
[Guid("B091C0DF-D2F5-4874-A75E-DB0A30C93561")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiUserAccount
```

## Properties

### <a id="CAMAPI_Application_ICamApiUserAccount_Login"></a> Login

```csharp
string Login { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Application_ICamApiUserAccount_ServerUrl"></a> ServerUrl

```csharp
string ServerUrl { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_Application_ICamApiUserAccount_GetAccessToken_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> GetAccessToken\(bool, out TResultStatus\)

```csharp
string GetAccessToken(bool Renew, out TResultStatus ResultStatus)
```

#### Parameters

`Renew` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

