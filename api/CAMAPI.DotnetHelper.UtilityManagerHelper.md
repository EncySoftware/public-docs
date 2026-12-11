# <a id="CAMAPI_DotnetHelper_UtilityManagerHelper"></a> Class UtilityManagerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiUtilityManager](CAMAPI.Utilities.ICamApiUtilityManager.md)

```csharp
public static class UtilityManagerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[UtilityManagerHelper](CAMAPI.DotnetHelper.UtilityManagerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_UtilityManagerHelper_Execute_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_ICamApiUtilityManager__System_String_"></a> Execute\(ComWrapper<ICamApiUtilityManager\>, string\)

Execute utility by UID (from its info)

```csharp
public static void Execute(this ComWrapper<ICamApiUtilityManager> managerCom, string uid)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUtilityManager](CAMAPI.Utilities.ICamApiUtilityManager.md)\>

`uid` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UtilityManagerHelper_GetListInfo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_ICamApiUtilityManager__"></a> GetListInfo\(ComWrapper<ICamApiUtilityManager\>\)

Get list with information about all utilities

```csharp
public static ComWrapper<ICamApiListUtilityInfo> GetListInfo(this ComWrapper<ICamApiUtilityManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUtilityManager](CAMAPI.Utilities.ICamApiUtilityManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListUtilityInfo](CAMAPI.Utilities.ICamApiListUtilityInfo.md)\>

### <a id="CAMAPI_DotnetHelper_UtilityManagerHelper_Reload_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_ICamApiUtilityManager__"></a> Reload\(ComWrapper<ICamApiUtilityManager\>\)

Reload utilities

```csharp
public static void Reload(this ComWrapper<ICamApiUtilityManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUtilityManager](CAMAPI.Utilities.ICamApiUtilityManager.md)\>

