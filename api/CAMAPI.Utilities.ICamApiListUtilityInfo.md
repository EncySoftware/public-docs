# <a id="CAMAPI_Utilities_ICamApiListUtilityInfo"></a> Interface ICamApiListUtilityInfo

Namespace: [CAMAPI.Utilities](CAMAPI.Utilities.md)  
Assembly: CAMAPI.Utilities.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("08E3B806-FAAC-43D2-AA7F-2E90EA147C39")]
public interface ICamApiListUtilityInfo
```

## Methods

### <a id="CAMAPI_Utilities_ICamApiListUtilityInfo_Add_CAMAPI_Utilities_IUtilButtonContext_"></a> Add\(IUtilButtonContext\)

```csharp
void Add(IUtilButtonContext utility)
```

#### Parameters

`utility` [IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)

### <a id="CAMAPI_Utilities_ICamApiListUtilityInfo_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="CAMAPI_Utilities_ICamApiListUtilityInfo_Count"></a> Count\(\)

```csharp
int Count()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Utilities_ICamApiListUtilityInfo_Get_System_Int32_"></a> Get\(int\)

```csharp
IUtilButtonContext Get(int index)
```

#### Parameters

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)

### <a id="CAMAPI_Utilities_ICamApiListUtilityInfo_GetByUid_System_String_"></a> GetByUid\(string\)

```csharp
IUtilButtonContext GetByUid(string Uid)
```

#### Parameters

`Uid` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)

### <a id="CAMAPI_Utilities_ICamApiListUtilityInfo_GetIndex_System_String_"></a> GetIndex\(string\)

```csharp
int GetIndex(string Uid)
```

#### Parameters

`Uid` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Utilities_ICamApiListUtilityInfo_Remove_CAMAPI_Utilities_IUtilButtonContext_"></a> Remove\(IUtilButtonContext\)

```csharp
void Remove(IUtilButtonContext utility)
```

#### Parameters

`utility` [IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)

### <a id="CAMAPI_Utilities_ICamApiListUtilityInfo_RemoveAt_System_Int32_"></a> RemoveAt\(int\)

```csharp
void RemoveAt(int index)
```

#### Parameters

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Utilities_ICamApiListUtilityInfo_Swap_System_Int32_System_Int32_"></a> Swap\(int, int\)

```csharp
void Swap(int index1, int index2)
```

#### Parameters

`index1` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`index2` [int](https://learn.microsoft.com/dotnet/api/system.int32)

