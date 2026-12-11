# <a id="CAMAPI_DotnetHelper_ListString"></a> Class ListString

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

C# realization of [IListString](CAMAPI.Generic.List.IListString.md)

```csharp
public class ListString : IListString
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ListString](CAMAPI.DotnetHelper.ListString.md)

#### Implements

[IListString](CAMAPI.Generic.List.IListString.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CAMAPI_DotnetHelper_ListString__ctor"></a> ListString\(\)

C# realization of [IListString](CAMAPI.Generic.List.IListString.md)

```csharp
public ListString()
```

### <a id="CAMAPI_DotnetHelper_ListString__ctor_System_String_System_Char_"></a> ListString\(string, char\)

C# realization of [IListString](CAMAPI.Generic.List.IListString.md)

```csharp
public ListString(string items, char separator)
```

#### Parameters

`items` [string](https://learn.microsoft.com/dotnet/api/system.string)

`separator` [char](https://learn.microsoft.com/dotnet/api/system.char)

## Methods

### <a id="CAMAPI_DotnetHelper_ListString_Add_System_String_"></a> Add\(string\)

```csharp
public void Add(string element)
```

#### Parameters

`element` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ListString_Clear"></a> Clear\(\)

```csharp
public void Clear()
```

### <a id="CAMAPI_DotnetHelper_ListString_Contains_System_String_"></a> Contains\(string\)

```csharp
public bool Contains(string element)
```

#### Parameters

`element` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ListString_Count"></a> Count\(\)

```csharp
public int Count()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ListString_Get_System_Int32_"></a> Get\(int\)

```csharp
public string Get(int index)
```

#### Parameters

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ListString_GetText_System_String_"></a> GetText\(string\)

```csharp
public string GetText(string delimiter)
```

#### Parameters

`delimiter` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ListString_Read_System_String_System_String_"></a> Read\(string, string\)

```csharp
public void Read(string elements, string delimiter)
```

#### Parameters

`elements` [string](https://learn.microsoft.com/dotnet/api/system.string)

`delimiter` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ListString_Remove_System_String_"></a> Remove\(string\)

```csharp
public void Remove(string element)
```

#### Parameters

`element` [string](https://learn.microsoft.com/dotnet/api/system.string)

