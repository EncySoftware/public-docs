# <a id="CAMAPI_DotnetHelper_ListComWrapper_1"></a> Class ListComWrapper<T\>

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

List for COM wrappers - correctly adds and removes items. Also disposes all items on Dispose call

```csharp
public class ListComWrapper<T> : IList<ComWrapper<T>>, ICollection<ComWrapper<T>>, IEnumerable<ComWrapper<T>>, IEnumerable, IDisposable
```

#### Type Parameters

`T` 

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ListComWrapper<T\>](CAMAPI.DotnetHelper.ListComWrapper\-1.md)

#### Implements

[IList<ComWrapper<T\>\>](https://learn.microsoft.com/dotnet/api/system.collections.generic.ilist\-1), 
[ICollection<ComWrapper<T\>\>](https://learn.microsoft.com/dotnet/api/system.collections.generic.icollection\-1), 
[IEnumerable<ComWrapper<T\>\>](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1), 
[IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.ienumerable), 
[IDisposable](https://learn.microsoft.com/dotnet/api/system.idisposable)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CAMAPI_DotnetHelper_ListComWrapper_1__ctor"></a> ListComWrapper\(\)

```csharp
public ListComWrapper()
```

## Properties

### <a id="CAMAPI_DotnetHelper_ListComWrapper_1_Count"></a> Count

Number of items

```csharp
public int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ListComWrapper_1_IsReadOnly"></a> IsReadOnly

Always false - list is modifiable

```csharp
public bool IsReadOnly { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ListComWrapper_1_Item_System_Int32_"></a> this\[int\]

Get or set item at index. Setting transfers ownership, so input item will no longer own the COM object

```csharp
public ComWrapper<T> this[int index] { get; set; }
```

#### Property Value

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<T\>

## Methods

### <a id="CAMAPI_DotnetHelper_ListComWrapper_1_Add_CAMAPI_DotnetHelper_ComWrapper__0__"></a> Add\(ComWrapper<T\>\)

Add item, transferring ownership, so input item will no longer own the COM object

```csharp
public void Add(ComWrapper<T> item)
```

#### Parameters

`item` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<T\>

#### Examples

<pre><code class="lang-csharp">foreach (var coEdgeCom in loopCom.EnumerateCoEdges())
{
    curves.Add(coEdgeCom.Geometry());
}</code></pre>

### <a id="CAMAPI_DotnetHelper_ListComWrapper_1_Clear"></a> Clear\(\)

Clear all items, disposing them

```csharp
public void Clear()
```

### <a id="CAMAPI_DotnetHelper_ListComWrapper_1_Contains_CAMAPI_DotnetHelper_ComWrapper__0__"></a> Contains\(ComWrapper<T\>\)

Compares items by equality of underlying COM objects

```csharp
public bool Contains(ComWrapper<T> item)
```

#### Parameters

`item` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<T\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ListComWrapper_1_CopyTo_CAMAPI_DotnetHelper_ComWrapper__0____System_Int32_"></a> CopyTo\(ComWrapper<T\>\[\], int\)

Copy to array of COM wrappers, transferring ownership, so input array items will no longer own the COM objects

```csharp
public void CopyTo(ComWrapper<T>[] array, int arrayIndex)
```

#### Parameters

`array` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<T\>\[\]

`arrayIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ListComWrapper_1_Dispose"></a> Dispose\(\)

Dispose all items and clear the list

```csharp
public void Dispose()
```

### <a id="CAMAPI_DotnetHelper_ListComWrapper_1_GetEnumerator"></a> GetEnumerator\(\)

Enumerator over COM wrappers

```csharp
public IEnumerator<ComWrapper<T>> GetEnumerator()
```

#### Returns

 [IEnumerator](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerator\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<T\>\>

### <a id="CAMAPI_DotnetHelper_ListComWrapper_1_IndexOf_CAMAPI_DotnetHelper_ComWrapper__0__"></a> IndexOf\(ComWrapper<T\>\)

Compares items by equality of underlying COM objects

```csharp
public int IndexOf(ComWrapper<T> item)
```

#### Parameters

`item` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<T\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ListComWrapper_1_Insert_System_Int32_CAMAPI_DotnetHelper_ComWrapper__0__"></a> Insert\(int, ComWrapper<T\>\)

Insert item at index, transferring ownership, so input item will no longer own the COM object

```csharp
public void Insert(int index, ComWrapper<T> item)
```

#### Parameters

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`item` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<T\>

### <a id="CAMAPI_DotnetHelper_ListComWrapper_1_Remove_CAMAPI_DotnetHelper_ComWrapper__0__"></a> Remove\(ComWrapper<T\>\)

Removes item, comparing by equality of underlying COM objects. Disposes removed item.

```csharp
public bool Remove(ComWrapper<T> item)
```

#### Parameters

`item` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<T\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ListComWrapper_1_RemoveAt_System_Int32_"></a> RemoveAt\(int\)

Remove item at index, disposing it

```csharp
public void RemoveAt(int index)
```

#### Parameters

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

