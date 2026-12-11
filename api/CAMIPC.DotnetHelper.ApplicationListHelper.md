# <a id="CAMIPC_DotnetHelper_ApplicationListHelper"></a> Class ApplicationListHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcListApplication](CAMIPC.Application.ICamIpcListApplication.md)

```csharp
public static class ApplicationListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ApplicationListHelper](CAMIPC.DotnetHelper.ApplicationListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ApplicationListHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcListApplication__"></a> Count\(ComWrapper<ICamIpcListApplication\>\)

Count of instances

```csharp
public static int Count(this ComWrapper<ICamIpcListApplication> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListApplication](CAMIPC.Application.ICamIpcListApplication.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ApplicationListHelper_EnumerateList_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcListApplication__"></a> EnumerateList\(ComWrapper<ICamIpcListApplication\>\)

Enumerates all applications in the list. Each item is disposed when the iterator advances —
do not keep a reference to a yielded wrapper outside the foreach body.

```csharp
public static IEnumerable<ComWrapper<ICamIpcApplication>> EnumerateList(this ComWrapper<ICamIpcListApplication> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListApplication](CAMIPC.Application.ICamIpcListApplication.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>\>

### <a id="CAMIPC_DotnetHelper_ApplicationListHelper_GetApplication_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcListApplication__System_Int32_"></a> GetApplication\(ComWrapper<ICamIpcListApplication\>, int\)

Get application by index

```csharp
public static ComWrapper<ICamIpcApplication> GetApplication(this ComWrapper<ICamIpcListApplication> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListApplication](CAMIPC.Application.ICamIpcListApplication.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationListHelper_GetByProcessId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcListApplication__System_Int32_"></a> GetByProcessId\(ComWrapper<ICamIpcListApplication\>, int\)

Get application by process ID. Returns null wrapper if not found.

```csharp
public static ComWrapper<ICamIpcApplication> GetByProcessId(this ComWrapper<ICamIpcListApplication> listCom, int processId)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListApplication](CAMIPC.Application.ICamIpcListApplication.md)\>

`processId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

