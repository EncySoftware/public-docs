# <a id="CAMAPI_Generic_Dictionary_IDictionaryStringString"></a> Interface IDictionaryStringString

Namespace: [CAMAPI.Generic.Dictionary](CAMAPI.Generic.Dictionary.md)  
Assembly: CAMAPI.Generic.Dictionary.dll  

```csharp
[Guid("FA315A70-1456-4255-9816-6800307C9DAD")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IDictionaryStringString
```

## Methods

### <a id="CAMAPI_Generic_Dictionary_IDictionaryStringString_Add_System_String_System_String_"></a> Add\(string, string\)

```csharp
void Add(string key, string value)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Generic_Dictionary_IDictionaryStringString_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="CAMAPI_Generic_Dictionary_IDictionaryStringString_Contains_System_String_"></a> Contains\(string\)

```csharp
bool Contains(string key)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Generic_Dictionary_IDictionaryStringString_Count"></a> Count\(\)

```csharp
int Count()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Generic_Dictionary_IDictionaryStringString_Get_System_String_"></a> Get\(string\)

```csharp
string Get(string key)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Generic_Dictionary_IDictionaryStringString_GetKeys"></a> GetKeys\(\)

```csharp
IListString GetKeys()
```

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_Generic_Dictionary_IDictionaryStringString_GetValues"></a> GetValues\(\)

```csharp
IListString GetValues()
```

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_Generic_Dictionary_IDictionaryStringString_Remove_System_String_"></a> Remove\(string\)

```csharp
void Remove(string key)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

