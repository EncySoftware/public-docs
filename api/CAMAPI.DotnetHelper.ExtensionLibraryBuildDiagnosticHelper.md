# <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuildDiagnosticHelper"></a> Class ExtensionLibraryBuildDiagnosticHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiExtensionLibraryBuildDiagnostic](CAMAPI.Extensions.ICamApiExtensionLibraryBuildDiagnostic.md)

```csharp
public static class ExtensionLibraryBuildDiagnosticHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionLibraryBuildDiagnosticHelper](CAMAPI.DotnetHelper.ExtensionLibraryBuildDiagnosticHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuildDiagnosticHelper_GetCode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibraryBuildDiagnostic__"></a> GetCode\(ComWrapper<ICamApiExtensionLibraryBuildDiagnostic\>\)

Code of the message: a compiler code such as CS0246, or a code of the builder itself such as ELB0001

```csharp
public static string GetCode(this ComWrapper<ICamApiExtensionLibraryBuildDiagnostic> diagnosticCom)
```

#### Parameters

`diagnosticCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuildDiagnostic](CAMAPI.Extensions.ICamApiExtensionLibraryBuildDiagnostic.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuildDiagnosticHelper_GetColumn_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibraryBuildDiagnostic__"></a> GetColumn\(ComWrapper<ICamApiExtensionLibraryBuildDiagnostic\>\)

One-based column of the message in the file; 0 when the message is not bound to a line

```csharp
public static int GetColumn(this ComWrapper<ICamApiExtensionLibraryBuildDiagnostic> diagnosticCom)
```

#### Parameters

`diagnosticCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuildDiagnostic](CAMAPI.Extensions.ICamApiExtensionLibraryBuildDiagnostic.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuildDiagnosticHelper_GetDescription_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibraryBuildDiagnostic__"></a> GetDescription\(ComWrapper<ICamApiExtensionLibraryBuildDiagnostic\>\)

Text of the message

```csharp
public static string GetDescription(this ComWrapper<ICamApiExtensionLibraryBuildDiagnostic> diagnosticCom)
```

#### Parameters

`diagnosticCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuildDiagnostic](CAMAPI.Extensions.ICamApiExtensionLibraryBuildDiagnostic.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuildDiagnosticHelper_GetFilePath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibraryBuildDiagnostic__"></a> GetFilePath\(ComWrapper<ICamApiExtensionLibraryBuildDiagnostic\>\)

Full path to the file of the message; empty when the message is not bound to a file

```csharp
public static string GetFilePath(this ComWrapper<ICamApiExtensionLibraryBuildDiagnostic> diagnosticCom)
```

#### Parameters

`diagnosticCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuildDiagnostic](CAMAPI.Extensions.ICamApiExtensionLibraryBuildDiagnostic.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuildDiagnosticHelper_GetLine_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibraryBuildDiagnostic__"></a> GetLine\(ComWrapper<ICamApiExtensionLibraryBuildDiagnostic\>\)

One-based line of the message in the file; 0 when the message is not bound to a line

```csharp
public static int GetLine(this ComWrapper<ICamApiExtensionLibraryBuildDiagnostic> diagnosticCom)
```

#### Parameters

`diagnosticCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuildDiagnostic](CAMAPI.Extensions.ICamApiExtensionLibraryBuildDiagnostic.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuildDiagnosticHelper_GetSeverity_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibraryBuildDiagnostic__"></a> GetSeverity\(ComWrapper<ICamApiExtensionLibraryBuildDiagnostic\>\)

Whether the message is an error or a warning

```csharp
public static TExtensionLibraryBuildDiagnosticSeverity GetSeverity(this ComWrapper<ICamApiExtensionLibraryBuildDiagnostic> diagnosticCom)
```

#### Parameters

`diagnosticCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuildDiagnostic](CAMAPI.Extensions.ICamApiExtensionLibraryBuildDiagnostic.md)\>

#### Returns

 [TExtensionLibraryBuildDiagnosticSeverity](CAMAPI.Extensions.TExtensionLibraryBuildDiagnosticSeverity.md)

