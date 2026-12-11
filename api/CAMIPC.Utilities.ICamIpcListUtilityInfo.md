# <a id="CAMIPC_Utilities_ICamIpcListUtilityInfo"></a> Interface ICamIpcListUtilityInfo

Namespace: [CAMIPC.Utilities](CAMIPC.Utilities.md)  
Assembly: CAMIPC.Utilities.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("F4A78D8D-8601-4FF7-B130-C161FE47E6FC")]
public interface ICamIpcListUtilityInfo
```

## Methods

### <a id="CAMIPC_Utilities_ICamIpcListUtilityInfo_Add_CAMIPC_Utilities_ICamIpcUtilityInfo_"></a> Add\(ICamIpcUtilityInfo\)

```csharp
void Add(ICamIpcUtilityInfo utility)
```

#### Parameters

`utility` [ICamIpcUtilityInfo](CAMIPC.Utilities.ICamIpcUtilityInfo.md)

### <a id="CAMIPC_Utilities_ICamIpcListUtilityInfo_Count"></a> Count\(\)

```csharp
int Count()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Utilities_ICamIpcListUtilityInfo_Get_System_Int32_"></a> Get\(int\)

```csharp
ICamIpcUtilityInfo Get(int index)
```

#### Parameters

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamIpcUtilityInfo](CAMIPC.Utilities.ICamIpcUtilityInfo.md)

### <a id="CAMIPC_Utilities_ICamIpcListUtilityInfo_Remove_CAMIPC_Utilities_ICamIpcUtilityInfo_"></a> Remove\(ICamIpcUtilityInfo\)

```csharp
void Remove(ICamIpcUtilityInfo utility)
```

#### Parameters

`utility` [ICamIpcUtilityInfo](CAMIPC.Utilities.ICamIpcUtilityInfo.md)

### <a id="CAMIPC_Utilities_ICamIpcListUtilityInfo_RemoveAt_System_Int32_"></a> RemoveAt\(int\)

```csharp
void RemoveAt(int index)
```

#### Parameters

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

