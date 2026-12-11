# <a id="CAMIPC_MachinesLibrary_ICamIpcMachineInfoIterator"></a> Interface ICamIpcMachineInfoIterator

Namespace: [CAMIPC.MachinesLibrary](CAMIPC.MachinesLibrary.md)  
Assembly: CAMIPC.MachinesLibrary.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("1E8A4C73-9D52-4F16-8B3A-6C7D0E9F2A41")]
public interface ICamIpcMachineInfoIterator
```

## Methods

### <a id="CAMIPC_MachinesLibrary_ICamIpcMachineInfoIterator_Current"></a> Current\(\)

```csharp
ICamIpcMachineInfo Current()
```

#### Returns

 [ICamIpcMachineInfo](CAMIPC.Machine.ICamIpcMachineInfo.md)

### <a id="CAMIPC_MachinesLibrary_ICamIpcMachineInfoIterator_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachinesLibrary_ICamIpcMachineInfoIterator_Next"></a> Next\(\)

```csharp
bool Next()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_MachinesLibrary_ICamIpcMachineInfoIterator_Reset"></a> Reset\(\)

```csharp
void Reset()
```

