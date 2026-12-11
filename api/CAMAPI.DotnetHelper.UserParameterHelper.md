# <a id="CAMAPI_DotnetHelper_UserParameterHelper"></a> Class UserParameterHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiUserParameter](CAMAPI.TechOperation.ICamApiUserParameter.md)

```csharp
public static class UserParameterHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[UserParameterHelper](CAMAPI.DotnetHelper.UserParameterHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_UserParameterHelper_Comment_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiUserParameter__"></a> Comment\(ComWrapper<ICamApiUserParameter\>\)

Free-form comment.

```csharp
public static string Comment(this ComWrapper<ICamApiUserParameter> paramCom)
```

#### Parameters

`paramCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserParameter](CAMAPI.TechOperation.ICamApiUserParameter.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UserParameterHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiUserParameter__"></a> Name\(ComWrapper<ICamApiUserParameter\>\)

Parameter name (identity within the list).

```csharp
public static string Name(this ComWrapper<ICamApiUserParameter> paramCom)
```

#### Parameters

`paramCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserParameter](CAMAPI.TechOperation.ICamApiUserParameter.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UserParameterHelper_SetComment_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiUserParameter__System_String_"></a> SetComment\(ComWrapper<ICamApiUserParameter\>, string\)

Set the free-form comment.

```csharp
public static void SetComment(this ComWrapper<ICamApiUserParameter> paramCom, string value)
```

#### Parameters

`paramCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserParameter](CAMAPI.TechOperation.ICamApiUserParameter.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UserParameterHelper_SetValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiUserParameter__System_String_"></a> SetValue\(ComWrapper<ICamApiUserParameter\>, string\)

Set the parameter string value.

```csharp
public static void SetValue(this ComWrapper<ICamApiUserParameter> paramCom, string value)
```

#### Parameters

`paramCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserParameter](CAMAPI.TechOperation.ICamApiUserParameter.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UserParameterHelper_Value_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiUserParameter__"></a> Value\(ComWrapper<ICamApiUserParameter\>\)

Parameter string value.

```csharp
public static string Value(this ComWrapper<ICamApiUserParameter> paramCom)
```

#### Parameters

`paramCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserParameter](CAMAPI.TechOperation.ICamApiUserParameter.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

