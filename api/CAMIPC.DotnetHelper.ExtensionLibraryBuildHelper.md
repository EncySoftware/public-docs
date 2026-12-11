# <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuildHelper"></a> Class ExtensionLibraryBuildHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcExtensionLibraryBuild](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuild.md)

```csharp
public static class ExtensionLibraryBuildHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionLibraryBuildHelper](CAMIPC.DotnetHelper.ExtensionLibraryBuildHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuildHelper_Cancel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuild__"></a> Cancel\(ComWrapper<ICamIpcExtensionLibraryBuild\>\)

Stop the build; does nothing when it has ended or has already started writing its files

```csharp
public static void Cancel(this ComWrapper<ICamIpcExtensionLibraryBuild> buildCom)
```

#### Parameters

`buildCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuild](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuild.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuildHelper_GetDiagnostics_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuild__"></a> GetDiagnostics\(ComWrapper<ICamIpcExtensionLibraryBuild\>\)

Errors and warnings of the build; empty while it is running

```csharp
public static ComWrapper<ICamIpcExtensionLibraryBuildDiagnosticList> GetDiagnostics(this ComWrapper<ICamIpcExtensionLibraryBuild> buildCom)
```

#### Parameters

`buildCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuild](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuild.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuildDiagnosticList](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuildDiagnosticList.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuildHelper_GetLibraryPath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuild__"></a> GetLibraryPath\(ComWrapper<ICamIpcExtensionLibraryBuild\>\)

Full path to the built library; empty unless the build succeeded

```csharp
public static string GetLibraryPath(this ComWrapper<ICamIpcExtensionLibraryBuild> buildCom)
```

#### Parameters

`buildCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuild](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuild.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuildHelper_GetSettingsPath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuild__"></a> GetSettingsPath\(ComWrapper<ICamIpcExtensionLibraryBuild\>\)

Full path to the *.settings.json put next to the library; empty unless the build succeeded

```csharp
public static string GetSettingsPath(this ComWrapper<ICamIpcExtensionLibraryBuild> buildCom)
```

#### Parameters

`buildCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuild](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuild.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuildHelper_GetState_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuild__"></a> GetState\(ComWrapper<ICamIpcExtensionLibraryBuild\>\)

Current state of the build

```csharp
public static TExtensionLibraryBuildState GetState(this ComWrapper<ICamIpcExtensionLibraryBuild> buildCom)
```

#### Parameters

`buildCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuild](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuild.md)\>

#### Returns

 [TExtensionLibraryBuildState](CAMAPI.Extensions.TExtensionLibraryBuildState.md)

### <a id="CAMIPC_DotnetHelper_ExtensionLibraryBuildHelper_WaitFor_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuild__System_Int32_"></a> WaitFor\(ComWrapper<ICamIpcExtensionLibraryBuild\>, int\)

Wait until the build ends or the timeout passes; a negative timeout waits without limit.
Returns true when the build has ended. No thread of CAM is held while waiting

```csharp
public static bool WaitFor(this ComWrapper<ICamIpcExtensionLibraryBuild> buildCom, int timeoutMs)
```

#### Parameters

`buildCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibraryBuild](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuild.md)\>

`timeoutMs` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

