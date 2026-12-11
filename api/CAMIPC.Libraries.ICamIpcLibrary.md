# <a id="CAMIPC_Libraries_ICamIpcLibrary"></a> Interface ICamIpcLibrary

Namespace: [CAMIPC.Libraries](CAMIPC.Libraries.md)  
Assembly: CAMIPC.Libraries.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("36FBA250-9D4F-413B-B967-CFBD1ED6CF8A")]
public interface ICamIpcLibrary
```

## Properties

### <a id="CAMIPC_Libraries_ICamIpcLibrary_FileName"></a> FileName

```csharp
string FileName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Libraries_ICamIpcLibrary_IsCurrent"></a> IsCurrent

```csharp
bool IsCurrent { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Libraries_ICamIpcLibrary_IsReadOnly"></a> IsReadOnly

```csharp
bool IsReadOnly { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Libraries_ICamIpcLibrary_Kind"></a> Kind

```csharp
TCamApiLibraryKind Kind { get; }
```

#### Property Value

 [TCamApiLibraryKind](CAMAPI.Libraries.TCamApiLibraryKind.md)

### <a id="CAMIPC_Libraries_ICamIpcLibrary_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMIPC_Libraries_ICamIpcLibrary_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

