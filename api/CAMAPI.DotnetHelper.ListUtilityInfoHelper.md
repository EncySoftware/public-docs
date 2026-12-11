# <a id="CAMAPI_DotnetHelper_ListUtilityInfoHelper"></a> Class ListUtilityInfoHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiListUtilityInfo](CAMAPI.Utilities.ICamApiListUtilityInfo.md)

```csharp
public static class ListUtilityInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ListUtilityInfoHelper](CAMAPI.DotnetHelper.ListUtilityInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ListUtilityInfoHelper_Add_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_ICamApiListUtilityInfo__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__"></a> Add\(ComWrapper<ICamApiListUtilityInfo\>, ComWrapper<IUtilButtonContext\>\)

Add utility to list

```csharp
public static void Add(this ComWrapper<ICamApiListUtilityInfo> listCom, ComWrapper<IUtilButtonContext> utility)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListUtilityInfo](CAMAPI.Utilities.ICamApiListUtilityInfo.md)\>

`utility` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

### <a id="CAMAPI_DotnetHelper_ListUtilityInfoHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_ICamApiListUtilityInfo__"></a> Clear\(ComWrapper<ICamApiListUtilityInfo\>\)

Delete all utilities in list

```csharp
public static void Clear(this ComWrapper<ICamApiListUtilityInfo> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListUtilityInfo](CAMAPI.Utilities.ICamApiListUtilityInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ListUtilityInfoHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_ICamApiListUtilityInfo__"></a> Count\(ComWrapper<ICamApiListUtilityInfo\>\)

Get number of utilities

```csharp
public static int Count(this ComWrapper<ICamApiListUtilityInfo> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListUtilityInfo](CAMAPI.Utilities.ICamApiListUtilityInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ListUtilityInfoHelper_Get_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_ICamApiListUtilityInfo__System_Int32_"></a> Get\(ComWrapper<ICamApiListUtilityInfo\>, int\)

Get utility at index

```csharp
public static ComWrapper<IUtilButtonContext> Get(this ComWrapper<ICamApiListUtilityInfo> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListUtilityInfo](CAMAPI.Utilities.ICamApiListUtilityInfo.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

### <a id="CAMAPI_DotnetHelper_ListUtilityInfoHelper_GetByUid_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_ICamApiListUtilityInfo__System_String_"></a> GetByUid\(ComWrapper<ICamApiListUtilityInfo\>, string\)

Get utility by UID

```csharp
public static ComWrapper<IUtilButtonContext> GetByUid(this ComWrapper<ICamApiListUtilityInfo> listCom, string uid)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListUtilityInfo](CAMAPI.Utilities.ICamApiListUtilityInfo.md)\>

`uid` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

### <a id="CAMAPI_DotnetHelper_ListUtilityInfoHelper_GetIndex_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_ICamApiListUtilityInfo__System_String_"></a> GetIndex\(ComWrapper<ICamApiListUtilityInfo\>, string\)

Get utility index in list by UID

```csharp
public static int GetIndex(this ComWrapper<ICamApiListUtilityInfo> listCom, string uid)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListUtilityInfo](CAMAPI.Utilities.ICamApiListUtilityInfo.md)\>

`uid` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ListUtilityInfoHelper_Remove_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_ICamApiListUtilityInfo__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__"></a> Remove\(ComWrapper<ICamApiListUtilityInfo\>, ComWrapper<IUtilButtonContext\>\)

Remove utility from list

```csharp
public static void Remove(this ComWrapper<ICamApiListUtilityInfo> listCom, ComWrapper<IUtilButtonContext> utility)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListUtilityInfo](CAMAPI.Utilities.ICamApiListUtilityInfo.md)\>

`utility` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

### <a id="CAMAPI_DotnetHelper_ListUtilityInfoHelper_RemoveAt_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_ICamApiListUtilityInfo__System_Int32_"></a> RemoveAt\(ComWrapper<ICamApiListUtilityInfo\>, int\)

Remove utility at index

```csharp
public static void RemoveAt(this ComWrapper<ICamApiListUtilityInfo> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListUtilityInfo](CAMAPI.Utilities.ICamApiListUtilityInfo.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ListUtilityInfoHelper_Swap_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_ICamApiListUtilityInfo__System_Int32_System_Int32_"></a> Swap\(ComWrapper<ICamApiListUtilityInfo\>, int, int\)

Swap two utilities in list

```csharp
public static void Swap(this ComWrapper<ICamApiListUtilityInfo> listCom, int index1, int index2)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListUtilityInfo](CAMAPI.Utilities.ICamApiListUtilityInfo.md)\>

`index1` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`index2` [int](https://learn.microsoft.com/dotnet/api/system.int32)

