# <a id="CAMAPI_Extensions_IStream"></a> Interface IStream

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("0000000C-0000-0000-C000-000000000046")]
public interface IStream : ISequentialStream
```

#### Implements

[ISequentialStream](CAMAPI.Extensions.ISequentialStream.md)

## Methods

### <a id="CAMAPI_Extensions_IStream_Clone_CAMAPI_Extensions_IStream__"></a> Clone\(out IStream\)

```csharp
void Clone(out IStream ppstm)
```

#### Parameters

`ppstm` [IStream](CAMAPI.Extensions.IStream.md)

### <a id="CAMAPI_Extensions_IStream_Commit_System_UInt32_"></a> Commit\(uint\)

```csharp
void Commit(uint grfCommitFlags)
```

#### Parameters

`grfCommitFlags` [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

### <a id="CAMAPI_Extensions_IStream_LockRegion_CAMAPI_Extensions__ULARGE_INTEGER_CAMAPI_Extensions__ULARGE_INTEGER_System_UInt32_"></a> LockRegion\(\_ULARGE\_INTEGER, \_ULARGE\_INTEGER, uint\)

```csharp
void LockRegion(_ULARGE_INTEGER libOffset, _ULARGE_INTEGER cb, uint dwLockType)
```

#### Parameters

`libOffset` [\_ULARGE\_INTEGER](CAMAPI.Extensions.\_ULARGE\_INTEGER.md)

`cb` [\_ULARGE\_INTEGER](CAMAPI.Extensions.\_ULARGE\_INTEGER.md)

`dwLockType` [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

### <a id="CAMAPI_Extensions_IStream_RemoteCopyTo_CAMAPI_Extensions_IStream_CAMAPI_Extensions__ULARGE_INTEGER_CAMAPI_Extensions__ULARGE_INTEGER__CAMAPI_Extensions__ULARGE_INTEGER__"></a> RemoteCopyTo\(IStream, \_ULARGE\_INTEGER, out \_ULARGE\_INTEGER, out \_ULARGE\_INTEGER\)

```csharp
void RemoteCopyTo(IStream pstm, _ULARGE_INTEGER cb, out _ULARGE_INTEGER pcbRead, out _ULARGE_INTEGER pcbWritten)
```

#### Parameters

`pstm` [IStream](CAMAPI.Extensions.IStream.md)

`cb` [\_ULARGE\_INTEGER](CAMAPI.Extensions.\_ULARGE\_INTEGER.md)

`pcbRead` [\_ULARGE\_INTEGER](CAMAPI.Extensions.\_ULARGE\_INTEGER.md)

`pcbWritten` [\_ULARGE\_INTEGER](CAMAPI.Extensions.\_ULARGE\_INTEGER.md)

### <a id="CAMAPI_Extensions_IStream_RemoteRead_System_Byte__System_UInt32_System_UInt32__"></a> RemoteRead\(out byte, uint, out uint\)

```csharp
void RemoteRead(out byte pv, uint cb, out uint pcbRead)
```

#### Parameters

`pv` [byte](https://learn.microsoft.com/dotnet/api/system.byte)

`cb` [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

`pcbRead` [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

### <a id="CAMAPI_Extensions_IStream_RemoteSeek_CAMAPI_Extensions__LARGE_INTEGER_System_UInt32_CAMAPI_Extensions__ULARGE_INTEGER__"></a> RemoteSeek\(\_LARGE\_INTEGER, uint, out \_ULARGE\_INTEGER\)

```csharp
void RemoteSeek(_LARGE_INTEGER dlibMove, uint dwOrigin, out _ULARGE_INTEGER plibNewPosition)
```

#### Parameters

`dlibMove` [\_LARGE\_INTEGER](CAMAPI.Extensions.\_LARGE\_INTEGER.md)

`dwOrigin` [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

`plibNewPosition` [\_ULARGE\_INTEGER](CAMAPI.Extensions.\_ULARGE\_INTEGER.md)

### <a id="CAMAPI_Extensions_IStream_RemoteWrite_System_Byte__System_UInt32_System_UInt32__"></a> RemoteWrite\(ref byte, uint, out uint\)

```csharp
void RemoteWrite(ref byte pv, uint cb, out uint pcbWritten)
```

#### Parameters

`pv` [byte](https://learn.microsoft.com/dotnet/api/system.byte)

`cb` [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

`pcbWritten` [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

### <a id="CAMAPI_Extensions_IStream_Revert"></a> Revert\(\)

```csharp
void Revert()
```

### <a id="CAMAPI_Extensions_IStream_SetSize_CAMAPI_Extensions__ULARGE_INTEGER_"></a> SetSize\(\_ULARGE\_INTEGER\)

```csharp
void SetSize(_ULARGE_INTEGER libNewSize)
```

#### Parameters

`libNewSize` [\_ULARGE\_INTEGER](CAMAPI.Extensions.\_ULARGE\_INTEGER.md)

### <a id="CAMAPI_Extensions_IStream_Stat_CAMAPI_Extensions_tagSTATSTG__System_UInt32_"></a> Stat\(out tagSTATSTG, uint\)

```csharp
void Stat(out tagSTATSTG pstatstg, uint grfStatFlag)
```

#### Parameters

`pstatstg` [tagSTATSTG](CAMAPI.Extensions.tagSTATSTG.md)

`grfStatFlag` [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

### <a id="CAMAPI_Extensions_IStream_UnlockRegion_CAMAPI_Extensions__ULARGE_INTEGER_CAMAPI_Extensions__ULARGE_INTEGER_System_UInt32_"></a> UnlockRegion\(\_ULARGE\_INTEGER, \_ULARGE\_INTEGER, uint\)

```csharp
void UnlockRegion(_ULARGE_INTEGER libOffset, _ULARGE_INTEGER cb, uint dwLockType)
```

#### Parameters

`libOffset` [\_ULARGE\_INTEGER](CAMAPI.Extensions.\_ULARGE\_INTEGER.md)

`cb` [\_ULARGE\_INTEGER](CAMAPI.Extensions.\_ULARGE\_INTEGER.md)

`dwLockType` [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

