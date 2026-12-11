# <a id="CAMAPI_Extensions_ICamApiExtensionLibraryBuildDiagnosticList"></a> Interface ICamApiExtensionLibraryBuildDiagnosticList

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("DD4E2340-1951-43DE-9604-42DB0E9375D8")]
public interface ICamApiExtensionLibraryBuildDiagnosticList
```

## Methods

### <a id="CAMAPI_Extensions_ICamApiExtensionLibraryBuildDiagnosticList_Count"></a> Count\(\)

```csharp
int Count()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Extensions_ICamApiExtensionLibraryBuildDiagnosticList_Get_System_Int32_"></a> Get\(int\)

```csharp
ICamApiExtensionLibraryBuildDiagnostic Get(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamApiExtensionLibraryBuildDiagnostic](CAMAPI.Extensions.ICamApiExtensionLibraryBuildDiagnostic.md)

### <a id="CAMAPI_Extensions_ICamApiExtensionLibraryBuildDiagnosticList_Text"></a> Text\(\)

```csharp
string Text()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

