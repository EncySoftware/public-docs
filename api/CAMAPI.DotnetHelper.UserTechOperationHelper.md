# <a id="CAMAPI_DotnetHelper_UserTechOperationHelper"></a> Class UserTechOperationHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiUserTechOperationInfo](CAMAPI.UserTechOperation.ICamApiUserTechOperationInfo.md)

```csharp
public static class UserTechOperationHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[UserTechOperationHelper](CAMAPI.DotnetHelper.UserTechOperationHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_UserTechOperationHelper_BaseOperationTypeId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_UserTechOperation_ICamApiUserTechOperationInfo__"></a> BaseOperationTypeId\(ComWrapper<ICamApiUserTechOperationInfo\>\)

Id of the base operation type this user operation is bound to, same value as ICamApiTechOperationType.Id

```csharp
public static string BaseOperationTypeId(this ComWrapper<ICamApiUserTechOperationInfo> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserTechOperationInfo](CAMAPI.UserTechOperation.ICamApiUserTechOperationInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UserTechOperationHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_UserTechOperation_ICamApiUserTechOperationInfo__"></a> Caption\(ComWrapper<ICamApiUserTechOperationInfo\>\)

Caption of user operation

```csharp
public static string Caption(this ComWrapper<ICamApiUserTechOperationInfo> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserTechOperationInfo](CAMAPI.UserTechOperation.ICamApiUserTechOperationInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UserTechOperationHelper_GUID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_UserTechOperation_ICamApiUserTechOperationInfo__"></a> GUID\(ComWrapper<ICamApiUserTechOperationInfo\>\)

Unique identifier of user operation

```csharp
public static string GUID(this ComWrapper<ICamApiUserTechOperationInfo> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserTechOperationInfo](CAMAPI.UserTechOperation.ICamApiUserTechOperationInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UserTechOperationHelper_SetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_UserTechOperation_ICamApiUserTechOperationInfo__System_String_"></a> SetCaption\(ComWrapper<ICamApiUserTechOperationInfo\>, string\)

Caption of user operation

```csharp
public static void SetCaption(this ComWrapper<ICamApiUserTechOperationInfo> operationCom, string value)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserTechOperationInfo](CAMAPI.UserTechOperation.ICamApiUserTechOperationInfo.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UserTechOperationHelper_SetXMLProp_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_UserTechOperation_ICamApiUserTechOperationInfo__CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> SetXMLProp\(ComWrapper<ICamApiUserTechOperationInfo\>, ComWrapper<IST\_XMLPropPointer\>\)

Information about current user operation. Reference to base tech operation XML props stores in Arr['RefOperations'][0]

```csharp
public static void SetXMLProp(this ComWrapper<ICamApiUserTechOperationInfo> operationCom, ComWrapper<IST_XMLPropPointer> value)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserTechOperationInfo](CAMAPI.UserTechOperation.ICamApiUserTechOperationInfo.md)\>

`value` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

### <a id="CAMAPI_DotnetHelper_UserTechOperationHelper_XMLProp_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_UserTechOperation_ICamApiUserTechOperationInfo__"></a> XMLProp\(ComWrapper<ICamApiUserTechOperationInfo\>\)

Information about current user operation. Reference to base tech operation XML props stores in Arr['RefOperations'][0]

```csharp
public static ComWrapper<IST_XMLPropPointer> XMLProp(this ComWrapper<ICamApiUserTechOperationInfo> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserTechOperationInfo](CAMAPI.UserTechOperation.ICamApiUserTechOperationInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

