# <a id="CAMAPI_Extensions_ICamApiExtensionLibraryBuildDiagnostic"></a> Interface ICamApiExtensionLibraryBuildDiagnostic

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[Guid("8DDC486F-C5D5-4E1E-B942-D967F743CA5B")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiExtensionLibraryBuildDiagnostic
```

## Properties

### <a id="CAMAPI_Extensions_ICamApiExtensionLibraryBuildDiagnostic_Code"></a> Code

```csharp
string Code { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_ICamApiExtensionLibraryBuildDiagnostic_Column"></a> Column

```csharp
int Column { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Extensions_ICamApiExtensionLibraryBuildDiagnostic_Description"></a> Description

```csharp
string Description { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_ICamApiExtensionLibraryBuildDiagnostic_FilePath"></a> FilePath

```csharp
string FilePath { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_ICamApiExtensionLibraryBuildDiagnostic_Line"></a> Line

```csharp
int Line { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Extensions_ICamApiExtensionLibraryBuildDiagnostic_Severity"></a> Severity

```csharp
TExtensionLibraryBuildDiagnosticSeverity Severity { get; }
```

#### Property Value

 [TExtensionLibraryBuildDiagnosticSeverity](CAMAPI.Extensions.TExtensionLibraryBuildDiagnosticSeverity.md)

