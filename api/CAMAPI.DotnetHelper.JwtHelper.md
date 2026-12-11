# <a id="CAMAPI_DotnetHelper_JwtHelper"></a> Class JwtHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Reads a claim from a JWT access token. The token the account gives carries the user's claims (email, name);
an extension that holds the token reads them without a separate request.

```csharp
public static class JwtHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[JwtHelper](CAMAPI.DotnetHelper.JwtHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_JwtHelper_ReadClaim_System_String_System_String_"></a> ReadClaim\(string, string\)

Value of the claim from the payload of the JWT; empty when the token is not a JWT, has no such claim, or the
claim is not a string

```csharp
public static string ReadClaim(string token, string claim)
```

#### Parameters

`token` [string](https://learn.microsoft.com/dotnet/api/system.string)

`claim` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

