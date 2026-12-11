# <a id="CAMIPC_DotnetHelper_UserParametersListHelper"></a> Class UserParametersListHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcUserParametersList](CAMIPC.TechOperation.ICamIpcUserParametersList.md)

```csharp
public static class UserParametersListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[UserParametersListHelper](CAMIPC.DotnetHelper.UserParametersListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_UserParametersListHelper_Add_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcUserParametersList__System_String_System_String_System_String_"></a> Add\(ComWrapper<ICamIpcUserParametersList\>, string, string, string\)

Add a parameter. If a parameter with the same name already exists, its
Value and Comment are updated. Returns the added or updated parameter.
Throws when the name is not one the core accepts.

```csharp
public static ComWrapper<ICamIpcUserParameter> Add(this ComWrapper<ICamIpcUserParametersList> listCom, string name, string value, string comment = "")
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcUserParametersList](CAMIPC.TechOperation.ICamIpcUserParametersList.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`comment` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcUserParameter](CAMIPC.TechOperation.ICamIpcUserParameter.md)\>

### <a id="CAMIPC_DotnetHelper_UserParametersListHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcUserParametersList__"></a> Count\(ComWrapper<ICamIpcUserParametersList\>\)

Number of user parameters.

```csharp
public static int Count(this ComWrapper<ICamIpcUserParametersList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcUserParametersList](CAMIPC.TechOperation.ICamIpcUserParametersList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_UserParametersListHelper_Delete_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcUserParametersList__System_String_"></a> Delete\(ComWrapper<ICamIpcUserParametersList\>, string\)

Delete the parameter with the given name. Returns false if there was no such parameter.

```csharp
public static bool Delete(this ComWrapper<ICamIpcUserParametersList> listCom, string name)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcUserParametersList](CAMIPC.TechOperation.ICamIpcUserParametersList.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_UserParametersListHelper_FindByName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcUserParametersList__System_String_"></a> FindByName\(ComWrapper<ICamIpcUserParametersList\>, string\)

Parameter with the given name, or a wrapper around nil (check IsNull) if not found.

```csharp
public static ComWrapper<ICamIpcUserParameter> FindByName(this ComWrapper<ICamIpcUserParametersList> listCom, string name)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcUserParametersList](CAMIPC.TechOperation.ICamIpcUserParametersList.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcUserParameter](CAMIPC.TechOperation.ICamIpcUserParameter.md)\>

### <a id="CAMIPC_DotnetHelper_UserParametersListHelper_GetItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcUserParametersList__System_Int32_"></a> GetItem\(ComWrapper<ICamIpcUserParametersList\>, int\)

Parameter at the given index. Throws if the index is out of range.

```csharp
public static ComWrapper<ICamIpcUserParameter> GetItem(this ComWrapper<ICamIpcUserParametersList> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcUserParametersList](CAMIPC.TechOperation.ICamIpcUserParametersList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcUserParameter](CAMIPC.TechOperation.ICamIpcUserParameter.md)\>

### <a id="CAMIPC_DotnetHelper_UserParametersListHelper_IndexOf_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcUserParametersList__System_String_"></a> IndexOf\(ComWrapper<ICamIpcUserParametersList\>, string\)

Index of the parameter with the given name, or -1 if not found.

```csharp
public static int IndexOf(this ComWrapper<ICamIpcUserParametersList> listCom, string name)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcUserParametersList](CAMIPC.TechOperation.ICamIpcUserParametersList.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

