# <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuildDiagnosticListHelper"></a> Class ExtensionLibraryBuildDiagnosticListHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiExtensionLibraryBuildDiagnosticList](CAMAPI.Extensions.ICamApiExtensionLibraryBuildDiagnosticList.md)

```csharp
public static class ExtensionLibraryBuildDiagnosticListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionLibraryBuildDiagnosticListHelper](CAMAPI.DotnetHelper.ExtensionLibraryBuildDiagnosticListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuildDiagnosticListHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibraryBuildDiagnosticList__"></a> Count\(ComWrapper<ICamApiExtensionLibraryBuildDiagnosticList\>\)

Count of messages

```csharp
public static int Count(this ComWrapper<ICamApiExtensionLibraryBuildDiagnosticList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuildDiagnosticList](CAMAPI.Extensions.ICamApiExtensionLibraryBuildDiagnosticList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuildDiagnosticListHelper_GetItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibraryBuildDiagnosticList__System_Int32_"></a> GetItem\(ComWrapper<ICamApiExtensionLibraryBuildDiagnosticList\>, int\)

Message by zero-based index

```csharp
public static ComWrapper<ICamApiExtensionLibraryBuildDiagnostic> GetItem(this ComWrapper<ICamApiExtensionLibraryBuildDiagnosticList> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuildDiagnosticList](CAMAPI.Extensions.ICamApiExtensionLibraryBuildDiagnosticList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuildDiagnostic](CAMAPI.Extensions.ICamApiExtensionLibraryBuildDiagnostic.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuildDiagnosticListHelper_GetText_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibraryBuildDiagnosticList__"></a> GetText\(ComWrapper<ICamApiExtensionLibraryBuildDiagnosticList\>\)

All messages, one per line: "full path(line,col): error CS0246: text" for a message bound
to a file, "error ELB0001: text" for any other

```csharp
public static string GetText(this ComWrapper<ICamApiExtensionLibraryBuildDiagnosticList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuildDiagnosticList](CAMAPI.Extensions.ICamApiExtensionLibraryBuildDiagnosticList.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

