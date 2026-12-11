# <a id="CAMAPI_DotnetHelper_ExtensionProjectStream"></a> Class ExtensionProjectStream

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

A System.IO.Stream view over a project COM stream. Context helpers transfer ownership to this adapter.

```csharp
public sealed class ExtensionProjectStream : Stream, IDisposable, IAsyncDisposable
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MarshalByRefObject](https://learn.microsoft.com/dotnet/api/system.marshalbyrefobject) ← 
[Stream](https://learn.microsoft.com/dotnet/api/system.io.stream) ← 
[ExtensionProjectStream](CAMAPI.DotnetHelper.ExtensionProjectStream.md)

#### Implements

[IDisposable](https://learn.microsoft.com/dotnet/api/system.idisposable), 
[IAsyncDisposable](https://learn.microsoft.com/dotnet/api/system.iasyncdisposable)

#### Inherited Members

[Stream.Null](https://learn.microsoft.com/dotnet/api/system.io.stream.null), 
[Stream.CopyTo\(Stream\)](https://learn.microsoft.com/dotnet/api/system.io.stream.copyto\#system\-io\-stream\-copyto\(system\-io\-stream\)), 
[Stream.CopyTo\(Stream, int\)](https://learn.microsoft.com/dotnet/api/system.io.stream.copyto\#system\-io\-stream\-copyto\(system\-io\-stream\-system\-int32\)), 
[Stream.CopyToAsync\(Stream\)](https://learn.microsoft.com/dotnet/api/system.io.stream.copytoasync\#system\-io\-stream\-copytoasync\(system\-io\-stream\)), 
[Stream.CopyToAsync\(Stream, int\)](https://learn.microsoft.com/dotnet/api/system.io.stream.copytoasync\#system\-io\-stream\-copytoasync\(system\-io\-stream\-system\-int32\)), 
[Stream.CopyToAsync\(Stream, CancellationToken\)](https://learn.microsoft.com/dotnet/api/system.io.stream.copytoasync\#system\-io\-stream\-copytoasync\(system\-io\-stream\-system\-threading\-cancellationtoken\)), 
[Stream.CopyToAsync\(Stream, int, CancellationToken\)](https://learn.microsoft.com/dotnet/api/system.io.stream.copytoasync\#system\-io\-stream\-copytoasync\(system\-io\-stream\-system\-int32\-system\-threading\-cancellationtoken\)), 
[Stream.Dispose\(\)](https://learn.microsoft.com/dotnet/api/system.io.stream.dispose\#system\-io\-stream\-dispose), 
[Stream.Close\(\)](https://learn.microsoft.com/dotnet/api/system.io.stream.close), 
[Stream.DisposeAsync\(\)](https://learn.microsoft.com/dotnet/api/system.io.stream.disposeasync), 
[Stream.Flush\(\)](https://learn.microsoft.com/dotnet/api/system.io.stream.flush), 
[Stream.FlushAsync\(\)](https://learn.microsoft.com/dotnet/api/system.io.stream.flushasync\#system\-io\-stream\-flushasync), 
[Stream.FlushAsync\(CancellationToken\)](https://learn.microsoft.com/dotnet/api/system.io.stream.flushasync\#system\-io\-stream\-flushasync\(system\-threading\-cancellationtoken\)), 
[Stream.BeginRead\(byte\[\], int, int, AsyncCallback?, object?\)](https://learn.microsoft.com/dotnet/api/system.io.stream.beginread), 
[Stream.EndRead\(IAsyncResult\)](https://learn.microsoft.com/dotnet/api/system.io.stream.endread), 
[Stream.ReadAsync\(byte\[\], int, int\)](https://learn.microsoft.com/dotnet/api/system.io.stream.readasync\#system\-io\-stream\-readasync\(system\-byte\(\)\-system\-int32\-system\-int32\)), 
[Stream.ReadAsync\(byte\[\], int, int, CancellationToken\)](https://learn.microsoft.com/dotnet/api/system.io.stream.readasync\#system\-io\-stream\-readasync\(system\-byte\(\)\-system\-int32\-system\-int32\-system\-threading\-cancellationtoken\)), 
[Stream.ReadAsync\(Memory<byte\>, CancellationToken\)](https://learn.microsoft.com/dotnet/api/system.io.stream.readasync\#system\-io\-stream\-readasync\(system\-memory\(\(system\-byte\)\)\-system\-threading\-cancellationtoken\)), 
[Stream.ReadExactlyAsync\(Memory<byte\>, CancellationToken\)](https://learn.microsoft.com/dotnet/api/system.io.stream.readexactlyasync\#system\-io\-stream\-readexactlyasync\(system\-memory\(\(system\-byte\)\)\-system\-threading\-cancellationtoken\)), 
[Stream.ReadExactlyAsync\(byte\[\], int, int, CancellationToken\)](https://learn.microsoft.com/dotnet/api/system.io.stream.readexactlyasync\#system\-io\-stream\-readexactlyasync\(system\-byte\(\)\-system\-int32\-system\-int32\-system\-threading\-cancellationtoken\)), 
[Stream.ReadAtLeastAsync\(Memory<byte\>, int, bool, CancellationToken\)](https://learn.microsoft.com/dotnet/api/system.io.stream.readatleastasync), 
[Stream.BeginWrite\(byte\[\], int, int, AsyncCallback?, object?\)](https://learn.microsoft.com/dotnet/api/system.io.stream.beginwrite), 
[Stream.EndWrite\(IAsyncResult\)](https://learn.microsoft.com/dotnet/api/system.io.stream.endwrite), 
[Stream.WriteAsync\(byte\[\], int, int\)](https://learn.microsoft.com/dotnet/api/system.io.stream.writeasync\#system\-io\-stream\-writeasync\(system\-byte\(\)\-system\-int32\-system\-int32\)), 
[Stream.WriteAsync\(byte\[\], int, int, CancellationToken\)](https://learn.microsoft.com/dotnet/api/system.io.stream.writeasync\#system\-io\-stream\-writeasync\(system\-byte\(\)\-system\-int32\-system\-int32\-system\-threading\-cancellationtoken\)), 
[Stream.WriteAsync\(ReadOnlyMemory<byte\>, CancellationToken\)](https://learn.microsoft.com/dotnet/api/system.io.stream.writeasync\#system\-io\-stream\-writeasync\(system\-readonlymemory\(\(system\-byte\)\)\-system\-threading\-cancellationtoken\)), 
[Stream.Seek\(long, SeekOrigin\)](https://learn.microsoft.com/dotnet/api/system.io.stream.seek), 
[Stream.SetLength\(long\)](https://learn.microsoft.com/dotnet/api/system.io.stream.setlength), 
[Stream.Read\(byte\[\], int, int\)](https://learn.microsoft.com/dotnet/api/system.io.stream.read\#system\-io\-stream\-read\(system\-byte\(\)\-system\-int32\-system\-int32\)), 
[Stream.Read\(Span<byte\>\)](https://learn.microsoft.com/dotnet/api/system.io.stream.read\#system\-io\-stream\-read\(system\-span\(\(system\-byte\)\)\)), 
[Stream.ReadByte\(\)](https://learn.microsoft.com/dotnet/api/system.io.stream.readbyte), 
[Stream.ReadExactly\(Span<byte\>\)](https://learn.microsoft.com/dotnet/api/system.io.stream.readexactly\#system\-io\-stream\-readexactly\(system\-span\(\(system\-byte\)\)\)), 
[Stream.ReadExactly\(byte\[\], int, int\)](https://learn.microsoft.com/dotnet/api/system.io.stream.readexactly\#system\-io\-stream\-readexactly\(system\-byte\(\)\-system\-int32\-system\-int32\)), 
[Stream.ReadAtLeast\(Span<byte\>, int, bool\)](https://learn.microsoft.com/dotnet/api/system.io.stream.readatleast), 
[Stream.Write\(byte\[\], int, int\)](https://learn.microsoft.com/dotnet/api/system.io.stream.write\#system\-io\-stream\-write\(system\-byte\(\)\-system\-int32\-system\-int32\)), 
[Stream.Write\(ReadOnlySpan<byte\>\)](https://learn.microsoft.com/dotnet/api/system.io.stream.write\#system\-io\-stream\-write\(system\-readonlyspan\(\(system\-byte\)\)\)), 
[Stream.WriteByte\(byte\)](https://learn.microsoft.com/dotnet/api/system.io.stream.writebyte), 
[Stream.Synchronized\(Stream\)](https://learn.microsoft.com/dotnet/api/system.io.stream.synchronized), 
[Stream.CanRead](https://learn.microsoft.com/dotnet/api/system.io.stream.canread), 
[Stream.CanWrite](https://learn.microsoft.com/dotnet/api/system.io.stream.canwrite), 
[Stream.CanSeek](https://learn.microsoft.com/dotnet/api/system.io.stream.canseek), 
[Stream.CanTimeout](https://learn.microsoft.com/dotnet/api/system.io.stream.cantimeout), 
[Stream.Length](https://learn.microsoft.com/dotnet/api/system.io.stream.length), 
[Stream.Position](https://learn.microsoft.com/dotnet/api/system.io.stream.position), 
[Stream.ReadTimeout](https://learn.microsoft.com/dotnet/api/system.io.stream.readtimeout), 
[Stream.WriteTimeout](https://learn.microsoft.com/dotnet/api/system.io.stream.writetimeout), 
[MarshalByRefObject.GetLifetimeService\(\)](https://learn.microsoft.com/dotnet/api/system.marshalbyrefobject.getlifetimeservice), 
[MarshalByRefObject.InitializeLifetimeService\(\)](https://learn.microsoft.com/dotnet/api/system.marshalbyrefobject.initializelifetimeservice), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CAMAPI_DotnetHelper_ExtensionProjectStream__ctor_CAMAPI_Extensions_IStream_System_Boolean_System_Boolean_"></a> ExtensionProjectStream\(IStream, bool, bool\)

```csharp
public ExtensionProjectStream(IStream stream, bool writable, bool sequential = false)
```

#### Parameters

`stream` [IStream](CAMAPI.Extensions.IStream.md)

`writable` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`sequential` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectStream__ctor_System_Runtime_InteropServices_ComTypes_IStream_System_Boolean_System_Boolean_"></a> ExtensionProjectStream\(IStream, bool, bool\)

```csharp
public ExtensionProjectStream(IStream stream, bool writable, bool sequential = false)
```

#### Parameters

`stream` [IStream](CAMAPI.Extensions.IStream.md)

`writable` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`sequential` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Properties

### <a id="CAMAPI_DotnetHelper_ExtensionProjectStream_CanRead"></a> CanRead

```csharp
public override bool CanRead { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectStream_CanSeek"></a> CanSeek

```csharp
public override bool CanSeek { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectStream_CanWrite"></a> CanWrite

```csharp
public override bool CanWrite { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectStream_Length"></a> Length

```csharp
public override long Length { get; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectStream_Position"></a> Position

```csharp
public override long Position { get; set; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionProjectStream_Dispose_System_Boolean_"></a> Dispose\(bool\)

```csharp
protected override void Dispose(bool disposing)
```

#### Parameters

`disposing` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectStream_Flush"></a> Flush\(\)

```csharp
public override void Flush()
```

### <a id="CAMAPI_DotnetHelper_ExtensionProjectStream_Read_System_Byte___System_Int32_System_Int32_"></a> Read\(byte\[\], int, int\)

```csharp
public override int Read(byte[] buffer, int offset, int count)
```

#### Parameters

`buffer` [byte](https://learn.microsoft.com/dotnet/api/system.byte)\[\]

`offset` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`count` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectStream_Seek_System_Int64_System_IO_SeekOrigin_"></a> Seek\(long, SeekOrigin\)

```csharp
public override long Seek(long offset, SeekOrigin origin)
```

#### Parameters

`offset` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`origin` [SeekOrigin](https://learn.microsoft.com/dotnet/api/system.io.seekorigin)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectStream_SetLength_System_Int64_"></a> SetLength\(long\)

```csharp
public override void SetLength(long value)
```

#### Parameters

`value` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_DotnetHelper_ExtensionProjectStream_Write_System_Byte___System_Int32_System_Int32_"></a> Write\(byte\[\], int, int\)

```csharp
public override void Write(byte[] buffer, int offset, int count)
```

#### Parameters

`buffer` [byte](https://learn.microsoft.com/dotnet/api/system.byte)\[\]

`offset` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`count` [int](https://learn.microsoft.com/dotnet/api/system.int32)

