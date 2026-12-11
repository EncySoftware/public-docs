# <a id="CAMIPC_Libraries_ICamIpcThreadIterator"></a> Interface ICamIpcThreadIterator

Namespace: [CAMIPC.Libraries](CAMIPC.Libraries.md)  
Assembly: CAMIPC.Libraries.dll  

```csharp
[Guid("B772D733-7FF3-4C4A-9A99-672495A114DA")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcThreadIterator
```

## Methods

### <a id="CAMIPC_Libraries_ICamIpcThreadIterator_Current"></a> Current\(\)

```csharp
ICamIpcThread Current()
```

#### Returns

 [ICamIpcThread](CAMIPC.Libraries.ICamIpcThread.md)

### <a id="CAMIPC_Libraries_ICamIpcThreadIterator_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Libraries_ICamIpcThreadIterator_Next"></a> Next\(\)

```csharp
bool Next()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Libraries_ICamIpcThreadIterator_Reset"></a> Reset\(\)

```csharp
void Reset()
```

