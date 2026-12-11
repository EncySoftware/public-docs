# <a id="CAMIPC_Libraries_ICamIpcLibraryIterator"></a> Interface ICamIpcLibraryIterator

Namespace: [CAMIPC.Libraries](CAMIPC.Libraries.md)  
Assembly: CAMIPC.Libraries.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("66568369-4990-4C99-8EC3-BBD334919F55")]
public interface ICamIpcLibraryIterator
```

## Methods

### <a id="CAMIPC_Libraries_ICamIpcLibraryIterator_Current"></a> Current\(\)

```csharp
ICamIpcLibrary Current()
```

#### Returns

 [ICamIpcLibrary](CAMIPC.Libraries.ICamIpcLibrary.md)

### <a id="CAMIPC_Libraries_ICamIpcLibraryIterator_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Libraries_ICamIpcLibraryIterator_Next"></a> Next\(\)

```csharp
bool Next()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Libraries_ICamIpcLibraryIterator_Reset"></a> Reset\(\)

```csharp
void Reset()
```

