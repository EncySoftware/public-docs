# <a id="CAMIPC_DotnetHelper_ListExtensionTypeInfoHelper"></a> Class ListExtensionTypeInfoHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [IIpcListExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcListExtensionTypeInfo.md)

```csharp
public static class ListExtensionTypeInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ListExtensionTypeInfoHelper](CAMIPC.DotnetHelper.ListExtensionTypeInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ListExtensionTypeInfoHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcListExtensionTypeInfo__"></a> Count\(ComWrapper<IIpcListExtensionTypeInfo\>\)

Number of descriptions

```csharp
public static int Count(this ComWrapper<IIpcListExtensionTypeInfo> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcListExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcListExtensionTypeInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ListExtensionTypeInfoHelper_EnumerateExtensionTypeInfos_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcListExtensionTypeInfo__"></a> EnumerateExtensionTypeInfos\(ComWrapper<IIpcListExtensionTypeInfo\>\)

Enumerate all descriptions. Each item is disposed when the iterator advances:
do not keep a yielded wrapper outside the foreach body

```csharp
public static IEnumerable<ComWrapper<IIpcExtensionTypeInfo>> EnumerateExtensionTypeInfos(this ComWrapper<IIpcListExtensionTypeInfo> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcListExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcListExtensionTypeInfo.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>\>

### <a id="CAMIPC_DotnetHelper_ListExtensionTypeInfoHelper_Get_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcListExtensionTypeInfo__System_Int32_"></a> Get\(ComWrapper<IIpcListExtensionTypeInfo\>, int\)

Description at index (0..Count-1)

```csharp
public static ComWrapper<IIpcExtensionTypeInfo> Get(this ComWrapper<IIpcListExtensionTypeInfo> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcListExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcListExtensionTypeInfo.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>

