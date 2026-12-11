# <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuildDiagnosticHelper"></a> Class ExtensionLibraryBuildDiagnosticHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcExtensionLibraryBuildDiagnostic](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuildDiagnostic.md)

```csharp
public static class ExtensionLibraryBuildDiagnosticHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionLibraryBuildDiagnosticHelper](CAMIPC.DotnetHelper.ExtensionLibraryBuildDiagnosticHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuildDiagnosticHelper_GetCode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuildDiagnostic__"></a> GetCode\(ComWrapper<ICamIpcExtensionLibraryBuildDiagnostic\>\)

Code of the message: a compiler code such as CS0246, or a code of the builder itself such as ELB0001

```csharp
public static string GetCode(this ComWrapper<ICamIpcExtensionLibraryBuildDiagnostic> diagnosticCom)
```

#### Parameters

`diagnosticCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuildDiagnostic](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuildDiagnostic.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuildDiagnosticHelper_GetColumn_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuildDiagnostic__"></a> GetColumn\(ComWrapper<ICamIpcExtensionLibraryBuildDiagnostic\>\)

One-based column of the message in the file; 0 when the message is not bound to a line

```csharp
public static int GetColumn(this ComWrapper<ICamIpcExtensionLibraryBuildDiagnostic> diagnosticCom)
```

#### Parameters

`diagnosticCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuildDiagnostic](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuildDiagnostic.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuildDiagnosticHelper_GetDescription_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuildDiagnostic__"></a> GetDescription\(ComWrapper<ICamIpcExtensionLibraryBuildDiagnostic\>\)

Text of the message

```csharp
public static string GetDescription(this ComWrapper<ICamIpcExtensionLibraryBuildDiagnostic> diagnosticCom)
```

#### Parameters

`diagnosticCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuildDiagnostic](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuildDiagnostic.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuildDiagnosticHelper_GetFilePath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuildDiagnostic__"></a> GetFilePath\(ComWrapper<ICamIpcExtensionLibraryBuildDiagnostic\>\)

Full path to the file of the message; empty when the message is not bound to a file

```csharp
public static string GetFilePath(this ComWrapper<ICamIpcExtensionLibraryBuildDiagnostic> diagnosticCom)
```

#### Parameters

`diagnosticCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuildDiagnostic](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuildDiagnostic.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuildDiagnosticHelper_GetLine_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuildDiagnostic__"></a> GetLine\(ComWrapper<ICamIpcExtensionLibraryBuildDiagnostic\>\)

One-based line of the message in the file; 0 when the message is not bound to a line

```csharp
public static int GetLine(this ComWrapper<ICamIpcExtensionLibraryBuildDiagnostic> diagnosticCom)
```

#### Parameters

`diagnosticCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuildDiagnostic](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuildDiagnostic.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuildDiagnosticHelper_GetSeverity_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuildDiagnostic__"></a> GetSeverity\(ComWrapper<ICamIpcExtensionLibraryBuildDiagnostic\>\)

Whether the message is an error or a warning

```csharp
public static TExtensionLibraryBuildDiagnosticSeverity GetSeverity(this ComWrapper<ICamIpcExtensionLibraryBuildDiagnostic> diagnosticCom)
```

#### Parameters

`diagnosticCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuildDiagnostic](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuildDiagnostic.md)\>

#### Returns

 [TExtensionLibraryBuildDiagnosticSeverity](CAMAPI.Extensions.TExtensionLibraryBuildDiagnosticSeverity.md)

