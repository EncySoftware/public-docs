# <a id="CAMAPI_Libraries_ICamApiLibrary"></a> Interface ICamApiLibrary

Namespace: [CAMAPI.Libraries](CAMAPI.Libraries.md)  
Assembly: CAMAPI.Libraries.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("20352152-D7B3-473B-94EE-158ECC34132B")]
public interface ICamApiLibrary
```

## Properties

### <a id="CAMAPI_Libraries_ICamApiLibrary_FileName"></a> FileName

```csharp
string FileName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Libraries_ICamApiLibrary_IsCurrent"></a> IsCurrent

```csharp
bool IsCurrent { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Libraries_ICamApiLibrary_IsReadOnly"></a> IsReadOnly

```csharp
bool IsReadOnly { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Libraries_ICamApiLibrary_Kind"></a> Kind

```csharp
TCamApiLibraryKind Kind { get; }
```

#### Property Value

 [TCamApiLibraryKind](CAMAPI.Libraries.TCamApiLibraryKind.md)

### <a id="CAMAPI_Libraries_ICamApiLibrary_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

