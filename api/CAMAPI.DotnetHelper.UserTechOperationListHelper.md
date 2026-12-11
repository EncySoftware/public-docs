# <a id="CAMAPI_DotnetHelper_UserTechOperationListHelper"></a> Class UserTechOperationListHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiUserTechOperationList](CAMAPI.UserTechOperation.ICamApiUserTechOperationList.md)

```csharp
public static class UserTechOperationListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[UserTechOperationListHelper](CAMAPI.DotnetHelper.UserTechOperationListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_UserTechOperationListHelper_AddFromFile_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_UserTechOperation_ICamApiUserTechOperationList__System_String_"></a> AddFromFile\(ComWrapper<ICamApiUserTechOperationList\>, string\)

Add operation to the list from a file

```csharp
public static ComWrapper<ICamApiUserTechOperationInfo> AddFromFile(this ComWrapper<ICamApiUserTechOperationList> listCom, string fileName)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserTechOperationList](CAMAPI.UserTechOperation.ICamApiUserTechOperationList.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserTechOperationInfo](CAMAPI.UserTechOperation.ICamApiUserTechOperationInfo.md)\>

### <a id="CAMAPI_DotnetHelper_UserTechOperationListHelper_AddFromOp_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_UserTechOperation_ICamApiUserTechOperationList__System_String_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> AddFromOp\(ComWrapper<ICamApiUserTechOperationList\>, string, ComWrapper<ICamApiTechOperation\>\)

Add operation to the list from existing user tech operation

```csharp
public static ComWrapper<ICamApiUserTechOperationInfo> AddFromOp(this ComWrapper<ICamApiUserTechOperationList> listCom, string caption, ComWrapper<ICamApiTechOperation> operation)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserTechOperationList](CAMAPI.UserTechOperation.ICamApiUserTechOperationList.md)\>

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`operation` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserTechOperationInfo](CAMAPI.UserTechOperation.ICamApiUserTechOperationInfo.md)\>

### <a id="CAMAPI_DotnetHelper_UserTechOperationListHelper_CreateInstance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_UserTechOperation_ICamApiUserTechOperationList__"></a> CreateInstance\(ComWrapper<ICamApiUserTechOperationList\>\)

Create a new empty user tech operation instance

```csharp
public static ComWrapper<ICamApiUserTechOperationInfo> CreateInstance(this ComWrapper<ICamApiUserTechOperationList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserTechOperationList](CAMAPI.UserTechOperation.ICamApiUserTechOperationList.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserTechOperationInfo](CAMAPI.UserTechOperation.ICamApiUserTechOperationInfo.md)\>

### <a id="CAMAPI_DotnetHelper_UserTechOperationListHelper_Item_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_UserTechOperation_ICamApiUserTechOperationList__System_String_"></a> Item\(ComWrapper<ICamApiUserTechOperationList\>, string\)

Get operation by GUID

```csharp
public static ComWrapper<ICamApiUserTechOperationInfo> Item(this ComWrapper<ICamApiUserTechOperationList> listCom, string guid)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserTechOperationList](CAMAPI.UserTechOperation.ICamApiUserTechOperationList.md)\>

`guid` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserTechOperationInfo](CAMAPI.UserTechOperation.ICamApiUserTechOperationInfo.md)\>

### <a id="CAMAPI_DotnetHelper_UserTechOperationListHelper_ItemIds_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_UserTechOperation_ICamApiUserTechOperationList__"></a> ItemIds\(ComWrapper<ICamApiUserTechOperationList\>\)

List of item GUIDs

```csharp
public static ComWrapper<IListString> ItemIds(this ComWrapper<ICamApiUserTechOperationList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserTechOperationList](CAMAPI.UserTechOperation.ICamApiUserTechOperationList.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListString](CAMAPI.Generic.List.IListString.md)\>

### <a id="CAMAPI_DotnetHelper_UserTechOperationListHelper_Remove_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_UserTechOperation_ICamApiUserTechOperationList__System_String_"></a> Remove\(ComWrapper<ICamApiUserTechOperationList\>, string\)

Remove operation from the list by GUID

```csharp
public static void Remove(this ComWrapper<ICamApiUserTechOperationList> listCom, string guid)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserTechOperationList](CAMAPI.UserTechOperation.ICamApiUserTechOperationList.md)\>

`guid` [string](https://learn.microsoft.com/dotnet/api/system.string)

