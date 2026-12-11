# <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuildHelper"></a> Class ExtensionLibraryBuildHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiExtensionLibraryBuild](CAMAPI.Extensions.ICamApiExtensionLibraryBuild.md)

```csharp
public static class ExtensionLibraryBuildHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionLibraryBuildHelper](CAMAPI.DotnetHelper.ExtensionLibraryBuildHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuildHelper_Cancel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibraryBuild__"></a> Cancel\(ComWrapper<ICamApiExtensionLibraryBuild\>\)

Stop the build; does nothing when it has ended or has already started writing its files

```csharp
public static void Cancel(this ComWrapper<ICamApiExtensionLibraryBuild> buildCom)
```

#### Parameters

`buildCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuild](CAMAPI.Extensions.ICamApiExtensionLibraryBuild.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuildHelper_GetDiagnostics_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibraryBuild__"></a> GetDiagnostics\(ComWrapper<ICamApiExtensionLibraryBuild\>\)

Errors and warnings of the build; empty while it is running

```csharp
public static ComWrapper<ICamApiExtensionLibraryBuildDiagnosticList> GetDiagnostics(this ComWrapper<ICamApiExtensionLibraryBuild> buildCom)
```

#### Parameters

`buildCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuild](CAMAPI.Extensions.ICamApiExtensionLibraryBuild.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuildDiagnosticList](CAMAPI.Extensions.ICamApiExtensionLibraryBuildDiagnosticList.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuildHelper_GetLibraryPath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibraryBuild__"></a> GetLibraryPath\(ComWrapper<ICamApiExtensionLibraryBuild\>\)

Full path to the built library; empty unless the build succeeded

```csharp
public static string GetLibraryPath(this ComWrapper<ICamApiExtensionLibraryBuild> buildCom)
```

#### Parameters

`buildCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuild](CAMAPI.Extensions.ICamApiExtensionLibraryBuild.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuildHelper_GetSettingsPath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibraryBuild__"></a> GetSettingsPath\(ComWrapper<ICamApiExtensionLibraryBuild\>\)

Full path to the *.settings.json put next to the library; empty unless the build succeeded

```csharp
public static string GetSettingsPath(this ComWrapper<ICamApiExtensionLibraryBuild> buildCom)
```

#### Parameters

`buildCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuild](CAMAPI.Extensions.ICamApiExtensionLibraryBuild.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuildHelper_GetState_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibraryBuild__"></a> GetState\(ComWrapper<ICamApiExtensionLibraryBuild\>\)

Current state of the build

```csharp
public static TExtensionLibraryBuildState GetState(this ComWrapper<ICamApiExtensionLibraryBuild> buildCom)
```

#### Parameters

`buildCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuild](CAMAPI.Extensions.ICamApiExtensionLibraryBuild.md)\>

#### Returns

 [TExtensionLibraryBuildState](CAMAPI.Extensions.TExtensionLibraryBuildState.md)

### <a id="CAMAPI_DotnetHelper_ExtensionLibraryBuildHelper_WaitFor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibraryBuild__System_Int32_"></a> WaitFor\(ComWrapper<ICamApiExtensionLibraryBuild\>, int\)

Wait until the build ends or the timeout passes; a negative timeout waits without limit.
Returns true when the build has ended

```csharp
public static bool WaitFor(this ComWrapper<ICamApiExtensionLibraryBuild> buildCom, int timeoutMs)
```

#### Parameters

`buildCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibraryBuild](CAMAPI.Extensions.ICamApiExtensionLibraryBuild.md)\>

`timeoutMs` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

