# <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuildDiagnosticListHelper"></a> Class ExtensionLibraryBuildDiagnosticListHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcExtensionLibraryBuildDiagnosticList](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuildDiagnosticList.md)

```csharp
public static class ExtensionLibraryBuildDiagnosticListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionLibraryBuildDiagnosticListHelper](CAMIPC.DotnetHelper.ExtensionLibraryBuildDiagnosticListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuildDiagnosticListHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuildDiagnosticList__"></a> Count\(ComWrapper<ICamIpcExtensionLibraryBuildDiagnosticList\>\)

Count of messages

```csharp
public static int Count(this ComWrapper<ICamIpcExtensionLibraryBuildDiagnosticList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuildDiagnosticList](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuildDiagnosticList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuildDiagnosticListHelper_GetItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuildDiagnosticList__System_Int32_"></a> GetItem\(ComWrapper<ICamIpcExtensionLibraryBuildDiagnosticList\>, int\)

Message by zero-based index

```csharp
public static ComWrapper<ICamIpcExtensionLibraryBuildDiagnostic> GetItem(this ComWrapper<ICamIpcExtensionLibraryBuildDiagnosticList> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuildDiagnosticList](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuildDiagnosticList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuildDiagnostic](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuildDiagnostic.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuildDiagnosticListHelper_GetText_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuildDiagnosticList__"></a> GetText\(ComWrapper<ICamIpcExtensionLibraryBuildDiagnosticList\>\)

All messages, one per line: "full path(line,col): error CS0246: text" for a message bound
to a file, "error ELB0001: text" for any other

```csharp
public static string GetText(this ComWrapper<ICamIpcExtensionLibraryBuildDiagnosticList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuildDiagnosticList](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuildDiagnosticList.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

