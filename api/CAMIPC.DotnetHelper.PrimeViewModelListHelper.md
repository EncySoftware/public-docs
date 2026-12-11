# <a id="CAMIPC_DotnetHelper_PrimeViewModelListHelper"></a> Class PrimeViewModelListHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcListPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcListPrimeViewModel.md)

```csharp
public static class PrimeViewModelListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PrimeViewModelListHelper](CAMIPC.DotnetHelper.PrimeViewModelListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_PrimeViewModelListHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_PrimeViewModel_ICamIpcListPrimeViewModel__"></a> Count\(ComWrapper<ICamIpcListPrimeViewModel\>\)

Count of prime instances

```csharp
public static int Count(this ComWrapper<ICamIpcListPrimeViewModel> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcListPrimeViewModel.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_PrimeViewModelListHelper_EnumerateList_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_PrimeViewModel_ICamIpcListPrimeViewModel__"></a> EnumerateList\(ComWrapper<ICamIpcListPrimeViewModel\>\)

Enumerates all primes in the list. Caller is responsible for disposing each yielded item.

```csharp
public static IEnumerable<ComWrapper<ICamIpcPrimeViewModel>> EnumerateList(this ComWrapper<ICamIpcListPrimeViewModel> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcListPrimeViewModel.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcPrimeViewModel.md)\>\>

### <a id="CAMIPC_DotnetHelper_PrimeViewModelListHelper_Get_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_PrimeViewModel_ICamIpcListPrimeViewModel__System_Int32_"></a> Get\(ComWrapper<ICamIpcListPrimeViewModel\>, int\)

Get prime by index

```csharp
public static ComWrapper<ICamIpcPrimeViewModel> Get(this ComWrapper<ICamIpcListPrimeViewModel> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcListPrimeViewModel.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcPrimeViewModel.md)\>

### <a id="CAMIPC_DotnetHelper_PrimeViewModelListHelper_GetByProcessId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_PrimeViewModel_ICamIpcListPrimeViewModel__System_Int32_"></a> GetByProcessId\(ComWrapper<ICamIpcListPrimeViewModel\>, int\)

Get prime by process ID. Returns null wrapper if not found.

```csharp
public static ComWrapper<ICamIpcPrimeViewModel> GetByProcessId(this ComWrapper<ICamIpcListPrimeViewModel> listCom, int processId)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcListPrimeViewModel.md)\>

`processId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcPrimeViewModel.md)\>

