# <a id="CAMAPI_DotnetHelper_ExtensionSaveHelper"></a> Class ExtensionSaveHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Typical write operations over a borrowed stream returned by SaveContext. Call Include after writing.

```csharp
public sealed class ExtensionSaveHelper : IDisposable
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionSaveHelper](CAMAPI.DotnetHelper.ExtensionSaveHelper.md)

#### Implements

[IDisposable](https://learn.microsoft.com/dotnet/api/system.idisposable)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CAMAPI_DotnetHelper_ExtensionSaveHelper__ctor_CAMAPI_Extensions_IStream_"></a> ExtensionSaveHelper\(IStream\)

```csharp
public ExtensionSaveHelper(IStream stream)
```

#### Parameters

`stream` [IStream](CAMAPI.Extensions.IStream.md)

### <a id="CAMAPI_DotnetHelper_ExtensionSaveHelper__ctor_System_Runtime_InteropServices_ComTypes_IStream_"></a> ExtensionSaveHelper\(IStream\)

```csharp
public ExtensionSaveHelper(IStream stream)
```

#### Parameters

`stream` [IStream](CAMAPI.Extensions.IStream.md)

### <a id="CAMAPI_DotnetHelper_ExtensionSaveHelper__ctor_System_IO_Stream_System_Boolean_"></a> ExtensionSaveHelper\(Stream, bool\)

```csharp
public ExtensionSaveHelper(Stream stream, bool leaveOpen = true)
```

#### Parameters

`stream` [Stream](https://learn.microsoft.com/dotnet/api/system.io.stream)

`leaveOpen` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Properties

### <a id="CAMAPI_DotnetHelper_ExtensionSaveHelper_Stream"></a> Stream

```csharp
public Stream Stream { get; }
```

#### Property Value

 [Stream](https://learn.microsoft.com/dotnet/api/system.io.stream)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionSaveHelper_Dispose"></a> Dispose\(\)

```csharp
public void Dispose()
```

### <a id="CAMAPI_DotnetHelper_ExtensionSaveHelper_WriteAllBytes_System_Byte___"></a> WriteAllBytes\(byte\[\]\)

```csharp
public void WriteAllBytes(byte[] bytes)
```

#### Parameters

`bytes` [byte](https://learn.microsoft.com/dotnet/api/system.byte)\[\]

### <a id="CAMAPI_DotnetHelper_ExtensionSaveHelper_WriteAllLines_System_Collections_Generic_IEnumerable_System_String__System_Text_Encoding_"></a> WriteAllLines\(IEnumerable<string\>, Encoding?\)

```csharp
public void WriteAllLines(IEnumerable<string> lines, Encoding? encoding = null)
```

#### Parameters

`lines` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

`encoding` [Encoding](https://learn.microsoft.com/dotnet/api/system.text.encoding)?

### <a id="CAMAPI_DotnetHelper_ExtensionSaveHelper_WriteAllText_System_String_System_Text_Encoding_"></a> WriteAllText\(string, Encoding?\)

```csharp
public void WriteAllText(string text, Encoding? encoding = null)
```

#### Parameters

`text` [string](https://learn.microsoft.com/dotnet/api/system.string)

`encoding` [Encoding](https://learn.microsoft.com/dotnet/api/system.text.encoding)?

