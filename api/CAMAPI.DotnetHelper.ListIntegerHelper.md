# <a id="CAMAPI_DotnetHelper_ListIntegerHelper"></a> Class ListIntegerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [IListInteger](CAMAPI.Generic.List.IListInteger.md)

```csharp
public static class ListIntegerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ListIntegerHelper](CAMAPI.DotnetHelper.ListIntegerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ListIntegerHelper_Add_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Generic_List_IListInteger__System_Int32_"></a> Add\(ComWrapper<IListInteger\>, int\)

Add element to the list

```csharp
public static void Add(this ComWrapper<IListInteger> listCom, int element)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListInteger](CAMAPI.Generic.List.IListInteger.md)\>

`element` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ListIntegerHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Generic_List_IListInteger__"></a> Clear\(ComWrapper<IListInteger\>\)

Clear the list

```csharp
public static void Clear(this ComWrapper<IListInteger> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListInteger](CAMAPI.Generic.List.IListInteger.md)\>

### <a id="CAMAPI_DotnetHelper_ListIntegerHelper_Contains_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Generic_List_IListInteger__System_Int32_"></a> Contains\(ComWrapper<IListInteger\>, int\)

True if the list contains the element

```csharp
public static bool Contains(this ComWrapper<IListInteger> listCom, int element)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListInteger](CAMAPI.Generic.List.IListInteger.md)\>

`element` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ListIntegerHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Generic_List_IListInteger__"></a> Count\(ComWrapper<IListInteger\>\)

Count of elements in the list

```csharp
public static int Count(this ComWrapper<IListInteger> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListInteger](CAMAPI.Generic.List.IListInteger.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ListIntegerHelper_Get_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Generic_List_IListInteger__System_Int32_"></a> Get\(ComWrapper<IListInteger\>, int\)

Get element by index (0..Count-1)

```csharp
public static int Get(this ComWrapper<IListInteger> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListInteger](CAMAPI.Generic.List.IListInteger.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ListIntegerHelper_Remove_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Generic_List_IListInteger__System_Int32_"></a> Remove\(ComWrapper<IListInteger\>, int\)

Remove element from the list

```csharp
public static void Remove(this ComWrapper<IListInteger> listCom, int element)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListInteger](CAMAPI.Generic.List.IListInteger.md)\>

`element` [int](https://learn.microsoft.com/dotnet/api/system.int32)

