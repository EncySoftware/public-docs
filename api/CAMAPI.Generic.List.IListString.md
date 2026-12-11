# <a id="CAMAPI_Generic_List_IListString"></a> Interface IListString

Namespace: [CAMAPI.Generic.List](CAMAPI.Generic.List.md)  
Assembly: CAMAPI.Generic.List.dll  

```csharp
[Guid("E6A24EDA-5479-42B6-B5DF-BA76CB97053E")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IListString
```

## Methods

### <a id="CAMAPI_Generic_List_IListString_Add_System_String_"></a> Add\(string\)

```csharp
void Add(string element)
```

#### Parameters

`element` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Generic_List_IListString_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="CAMAPI_Generic_List_IListString_Contains_System_String_"></a> Contains\(string\)

```csharp
bool Contains(string element)
```

#### Parameters

`element` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Generic_List_IListString_Count"></a> Count\(\)

```csharp
int Count()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Generic_List_IListString_Get_System_Int32_"></a> Get\(int\)

```csharp
string Get(int index)
```

#### Parameters

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Generic_List_IListString_GetText_System_String_"></a> GetText\(string\)

```csharp
string GetText(string delimiter)
```

#### Parameters

`delimiter` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Generic_List_IListString_Read_System_String_System_String_"></a> Read\(string, string\)

```csharp
void Read(string elements, string delimiter)
```

#### Parameters

`elements` [string](https://learn.microsoft.com/dotnet/api/system.string)

`delimiter` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Generic_List_IListString_Remove_System_String_"></a> Remove\(string\)

```csharp
void Remove(string element)
```

#### Parameters

`element` [string](https://learn.microsoft.com/dotnet/api/system.string)

