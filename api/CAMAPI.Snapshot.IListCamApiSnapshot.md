# <a id="CAMAPI_Snapshot_IListCamApiSnapshot"></a> Interface IListCamApiSnapshot

Namespace: [CAMAPI.Snapshot](CAMAPI.Snapshot.md)  
Assembly: CAMAPI.Snapshot.dll  

```csharp
[Guid("AF268E44-2D57-4657-B3B2-C228AD0B35AF")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IListCamApiSnapshot
```

## Methods

### <a id="CAMAPI_Snapshot_IListCamApiSnapshot_Add_CAMAPI_Snapshot_ICamApiSnapshot_"></a> Add\(ICamApiSnapshot\)

```csharp
void Add(ICamApiSnapshot info)
```

#### Parameters

`info` [ICamApiSnapshot](CAMAPI.Snapshot.ICamApiSnapshot.md)

### <a id="CAMAPI_Snapshot_IListCamApiSnapshot_Count"></a> Count\(\)

```csharp
int Count()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Snapshot_IListCamApiSnapshot_Get_System_Int32_"></a> Get\(int\)

```csharp
ICamApiSnapshot Get(int index)
```

#### Parameters

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamApiSnapshot](CAMAPI.Snapshot.ICamApiSnapshot.md)

### <a id="CAMAPI_Snapshot_IListCamApiSnapshot_Remove_CAMAPI_Snapshot_ICamApiSnapshot_"></a> Remove\(ICamApiSnapshot\)

```csharp
void Remove(ICamApiSnapshot info)
```

#### Parameters

`info` [ICamApiSnapshot](CAMAPI.Snapshot.ICamApiSnapshot.md)

### <a id="CAMAPI_Snapshot_IListCamApiSnapshot_RemoveAt_System_Int32_"></a> RemoveAt\(int\)

```csharp
void RemoveAt(int index)
```

#### Parameters

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

