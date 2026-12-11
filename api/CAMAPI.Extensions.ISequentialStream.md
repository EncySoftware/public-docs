# <a id="CAMAPI_Extensions_ISequentialStream"></a> Interface ISequentialStream

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[Guid("0C733A30-2A1C-11CE-ADE5-00AA0044773D")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ISequentialStream
```

## Methods

### <a id="CAMAPI_Extensions_ISequentialStream_RemoteRead_System_Byte__System_UInt32_System_UInt32__"></a> RemoteRead\(out byte, uint, out uint\)

```csharp
void RemoteRead(out byte pv, uint cb, out uint pcbRead)
```

#### Parameters

`pv` [byte](https://learn.microsoft.com/dotnet/api/system.byte)

`cb` [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

`pcbRead` [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

### <a id="CAMAPI_Extensions_ISequentialStream_RemoteWrite_System_Byte__System_UInt32_System_UInt32__"></a> RemoteWrite\(ref byte, uint, out uint\)

```csharp
void RemoteWrite(ref byte pv, uint cb, out uint pcbWritten)
```

#### Parameters

`pv` [byte](https://learn.microsoft.com/dotnet/api/system.byte)

`cb` [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

`pcbWritten` [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

