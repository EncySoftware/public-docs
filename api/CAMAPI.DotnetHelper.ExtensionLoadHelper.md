# <a id="CAMAPI_DotnetHelper_ExtensionLoadHelper"></a> Class ExtensionLoadHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Typical read operations over a borrowed stream returned by LoadContext.

```csharp
public sealed class ExtensionLoadHelper : IDisposable
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionLoadHelper](CAMAPI.DotnetHelper.ExtensionLoadHelper.md)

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

### <a id="CAMAPI_DotnetHelper_ExtensionLoadHelper__ctor_CAMAPI_Extensions_IStream_"></a> ExtensionLoadHelper\(IStream\)

```csharp
public ExtensionLoadHelper(IStream stream)
```

#### Parameters

`stream` [IStream](CAMAPI.Extensions.IStream.md)

### <a id="CAMAPI_DotnetHelper_ExtensionLoadHelper__ctor_System_Runtime_InteropServices_ComTypes_IStream_"></a> ExtensionLoadHelper\(IStream\)

```csharp
public ExtensionLoadHelper(IStream stream)
```

#### Parameters

`stream` [IStream](CAMAPI.Extensions.IStream.md)

### <a id="CAMAPI_DotnetHelper_ExtensionLoadHelper__ctor_System_IO_Stream_System_Boolean_"></a> ExtensionLoadHelper\(Stream, bool\)

```csharp
public ExtensionLoadHelper(Stream stream, bool leaveOpen = true)
```

#### Parameters

`stream` [Stream](https://learn.microsoft.com/dotnet/api/system.io.stream)

`leaveOpen` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Properties

### <a id="CAMAPI_DotnetHelper_ExtensionLoadHelper_Stream"></a> Stream

```csharp
public Stream Stream { get; }
```

#### Property Value

 [Stream](https://learn.microsoft.com/dotnet/api/system.io.stream)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionLoadHelper_Dispose"></a> Dispose\(\)

```csharp
public void Dispose()
```

### <a id="CAMAPI_DotnetHelper_ExtensionLoadHelper_ReadAllBytes"></a> ReadAllBytes\(\)

```csharp
public byte[] ReadAllBytes()
```

#### Returns

 [byte](https://learn.microsoft.com/dotnet/api/system.byte)\[\]

### <a id="CAMAPI_DotnetHelper_ExtensionLoadHelper_ReadAllLines_System_Text_Encoding_"></a> ReadAllLines\(Encoding?\)

```csharp
public IList<string> ReadAllLines(Encoding? encoding = null)
```

#### Parameters

`encoding` [Encoding](https://learn.microsoft.com/dotnet/api/system.text.encoding)?

#### Returns

 [IList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ilist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMAPI_DotnetHelper_ExtensionLoadHelper_ReadAllText_System_Text_Encoding_"></a> ReadAllText\(Encoding?\)

```csharp
public string ReadAllText(Encoding? encoding = null)
```

#### Parameters

`encoding` [Encoding](https://learn.microsoft.com/dotnet/api/system.text.encoding)?

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

