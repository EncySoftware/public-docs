# <a id="CAMIPC_DotnetHelper_UserParameterHelper"></a> Class UserParameterHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcUserParameter](CAMIPC.TechOperation.ICamIpcUserParameter.md)

```csharp
public static class UserParameterHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[UserParameterHelper](CAMIPC.DotnetHelper.UserParameterHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_UserParameterHelper_Comment_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcUserParameter__"></a> Comment\(ComWrapper<ICamIpcUserParameter\>\)

Free-form comment.

```csharp
public static string Comment(this ComWrapper<ICamIpcUserParameter> paramCom)
```

#### Parameters

`paramCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcUserParameter](CAMIPC.TechOperation.ICamIpcUserParameter.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_UserParameterHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcUserParameter__"></a> Name\(ComWrapper<ICamIpcUserParameter\>\)

Parameter name (identity within the list).

```csharp
public static string Name(this ComWrapper<ICamIpcUserParameter> paramCom)
```

#### Parameters

`paramCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcUserParameter](CAMIPC.TechOperation.ICamIpcUserParameter.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_UserParameterHelper_SetComment_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcUserParameter__System_String_"></a> SetComment\(ComWrapper<ICamIpcUserParameter\>, string\)

Set the free-form comment.

```csharp
public static void SetComment(this ComWrapper<ICamIpcUserParameter> paramCom, string value)
```

#### Parameters

`paramCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcUserParameter](CAMIPC.TechOperation.ICamIpcUserParameter.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_UserParameterHelper_SetValue_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcUserParameter__System_String_"></a> SetValue\(ComWrapper<ICamIpcUserParameter\>, string\)

Set the parameter string value.

```csharp
public static void SetValue(this ComWrapper<ICamIpcUserParameter> paramCom, string value)
```

#### Parameters

`paramCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcUserParameter](CAMIPC.TechOperation.ICamIpcUserParameter.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_UserParameterHelper_Value_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcUserParameter__"></a> Value\(ComWrapper<ICamIpcUserParameter\>\)

Parameter string value.

```csharp
public static string Value(this ComWrapper<ICamIpcUserParameter> paramCom)
```

#### Parameters

`paramCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcUserParameter](CAMIPC.TechOperation.ICamIpcUserParameter.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

