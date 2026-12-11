# <a id="CAMAPI_DotnetHelper_ListExtensionTypeInfoHelper"></a> Class ListExtensionTypeInfoHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [IListExtensionTypeInfo](CAMAPI.Extensions.IListExtensionTypeInfo.md)

```csharp
public static class ListExtensionTypeInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ListExtensionTypeInfoHelper](CAMAPI.DotnetHelper.ListExtensionTypeInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ListExtensionTypeInfoHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IListExtensionTypeInfo__"></a> Count\(ComWrapper<IListExtensionTypeInfo\>\)

Number of descriptions

```csharp
public static int Count(this ComWrapper<IListExtensionTypeInfo> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListExtensionTypeInfo](CAMAPI.Extensions.IListExtensionTypeInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ListExtensionTypeInfoHelper_EnumerateExtensionTypeInfos_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IListExtensionTypeInfo__"></a> EnumerateExtensionTypeInfos\(ComWrapper<IListExtensionTypeInfo\>\)

Enumerate all descriptions. Each item is disposed when the iterator advances:
do not keep a yielded wrapper outside the foreach body

```csharp
public static IEnumerable<ComWrapper<IExtensionTypeInfo>> EnumerateExtensionTypeInfos(this ComWrapper<IListExtensionTypeInfo> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListExtensionTypeInfo](CAMAPI.Extensions.IListExtensionTypeInfo.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>\>

### <a id="CAMAPI_DotnetHelper_ListExtensionTypeInfoHelper_Get_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IListExtensionTypeInfo__System_Int32_"></a> Get\(ComWrapper<IListExtensionTypeInfo\>, int\)

Description at index (0..Count-1)

```csharp
public static ComWrapper<IExtensionTypeInfo> Get(this ComWrapper<IListExtensionTypeInfo> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListExtensionTypeInfo](CAMAPI.Extensions.IListExtensionTypeInfo.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

