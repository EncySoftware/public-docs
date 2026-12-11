# <a id="AssemblyLoaderTypes_IStream"></a> Interface IStream

Namespace: [AssemblyLoaderTypes](AssemblyLoaderTypes.md)  
Assembly: AssemblyLoaderTypes.dll  

```csharp
[Guid("0000000C-0000-0000-C000-000000000046")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IStream : ISequentialStream
```

#### Implements

[ISequentialStream](AssemblyLoaderTypes.ISequentialStream.md)

## Methods

### <a id="AssemblyLoaderTypes_IStream_Clone_AssemblyLoaderTypes_IStream__"></a> Clone\(out IStream\)

```csharp
void Clone(out IStream ppstm)
```

#### Parameters

`ppstm` [IStream](AssemblyLoaderTypes.IStream.md)

### <a id="AssemblyLoaderTypes_IStream_Commit_System_UInt32_"></a> Commit\(uint\)

```csharp
void Commit(uint grfCommitFlags)
```

#### Parameters

`grfCommitFlags` [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

### <a id="AssemblyLoaderTypes_IStream_LockRegion_AssemblyLoaderTypes__ULARGE_INTEGER_AssemblyLoaderTypes__ULARGE_INTEGER_System_UInt32_"></a> LockRegion\(\_ULARGE\_INTEGER, \_ULARGE\_INTEGER, uint\)

```csharp
void LockRegion(_ULARGE_INTEGER libOffset, _ULARGE_INTEGER cb, uint dwLockType)
```

#### Parameters

`libOffset` [\_ULARGE\_INTEGER](AssemblyLoaderTypes.\_ULARGE\_INTEGER.md)

`cb` [\_ULARGE\_INTEGER](AssemblyLoaderTypes.\_ULARGE\_INTEGER.md)

`dwLockType` [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

### <a id="AssemblyLoaderTypes_IStream_RemoteCopyTo_AssemblyLoaderTypes_IStream_AssemblyLoaderTypes__ULARGE_INTEGER_AssemblyLoaderTypes__ULARGE_INTEGER__AssemblyLoaderTypes__ULARGE_INTEGER__"></a> RemoteCopyTo\(IStream, \_ULARGE\_INTEGER, out \_ULARGE\_INTEGER, out \_ULARGE\_INTEGER\)

```csharp
void RemoteCopyTo(IStream pstm, _ULARGE_INTEGER cb, out _ULARGE_INTEGER pcbRead, out _ULARGE_INTEGER pcbWritten)
```

#### Parameters

`pstm` [IStream](AssemblyLoaderTypes.IStream.md)

`cb` [\_ULARGE\_INTEGER](AssemblyLoaderTypes.\_ULARGE\_INTEGER.md)

`pcbRead` [\_ULARGE\_INTEGER](AssemblyLoaderTypes.\_ULARGE\_INTEGER.md)

`pcbWritten` [\_ULARGE\_INTEGER](AssemblyLoaderTypes.\_ULARGE\_INTEGER.md)

### <a id="AssemblyLoaderTypes_IStream_RemoteRead_System_Byte__System_UInt32_System_UInt32__"></a> RemoteRead\(out byte, uint, out uint\)

```csharp
void RemoteRead(out byte pv, uint cb, out uint pcbRead)
```

#### Parameters

`pv` [byte](https://learn.microsoft.com/dotnet/api/system.byte)

`cb` [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

`pcbRead` [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

### <a id="AssemblyLoaderTypes_IStream_RemoteSeek_AssemblyLoaderTypes__LARGE_INTEGER_System_UInt32_AssemblyLoaderTypes__ULARGE_INTEGER__"></a> RemoteSeek\(\_LARGE\_INTEGER, uint, out \_ULARGE\_INTEGER\)

```csharp
void RemoteSeek(_LARGE_INTEGER dlibMove, uint dwOrigin, out _ULARGE_INTEGER plibNewPosition)
```

#### Parameters

`dlibMove` [\_LARGE\_INTEGER](AssemblyLoaderTypes.\_LARGE\_INTEGER.md)

`dwOrigin` [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

`plibNewPosition` [\_ULARGE\_INTEGER](AssemblyLoaderTypes.\_ULARGE\_INTEGER.md)

### <a id="AssemblyLoaderTypes_IStream_RemoteWrite_System_Byte__System_UInt32_System_UInt32__"></a> RemoteWrite\(ref byte, uint, out uint\)

```csharp
void RemoteWrite(ref byte pv, uint cb, out uint pcbWritten)
```

#### Parameters

`pv` [byte](https://learn.microsoft.com/dotnet/api/system.byte)

`cb` [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

`pcbWritten` [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

### <a id="AssemblyLoaderTypes_IStream_Revert"></a> Revert\(\)

```csharp
void Revert()
```

### <a id="AssemblyLoaderTypes_IStream_SetSize_AssemblyLoaderTypes__ULARGE_INTEGER_"></a> SetSize\(\_ULARGE\_INTEGER\)

```csharp
void SetSize(_ULARGE_INTEGER libNewSize)
```

#### Parameters

`libNewSize` [\_ULARGE\_INTEGER](AssemblyLoaderTypes.\_ULARGE\_INTEGER.md)

### <a id="AssemblyLoaderTypes_IStream_Stat_AssemblyLoaderTypes_tagSTATSTG__System_UInt32_"></a> Stat\(out tagSTATSTG, uint\)

```csharp
void Stat(out tagSTATSTG pstatstg, uint grfStatFlag)
```

#### Parameters

`pstatstg` [tagSTATSTG](AssemblyLoaderTypes.tagSTATSTG.md)

`grfStatFlag` [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

### <a id="AssemblyLoaderTypes_IStream_UnlockRegion_AssemblyLoaderTypes__ULARGE_INTEGER_AssemblyLoaderTypes__ULARGE_INTEGER_System_UInt32_"></a> UnlockRegion\(\_ULARGE\_INTEGER, \_ULARGE\_INTEGER, uint\)

```csharp
void UnlockRegion(_ULARGE_INTEGER libOffset, _ULARGE_INTEGER cb, uint dwLockType)
```

#### Parameters

`libOffset` [\_ULARGE\_INTEGER](AssemblyLoaderTypes.\_ULARGE\_INTEGER.md)

`cb` [\_ULARGE\_INTEGER](AssemblyLoaderTypes.\_ULARGE\_INTEGER.md)

`dwLockType` [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

