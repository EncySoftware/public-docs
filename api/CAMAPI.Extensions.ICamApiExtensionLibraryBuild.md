# <a id="CAMAPI_Extensions_ICamApiExtensionLibraryBuild"></a> Interface ICamApiExtensionLibraryBuild

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("6C2C3FA2-F409-446C-97EC-08B8DD805E78")]
public interface ICamApiExtensionLibraryBuild
```

## Properties

### <a id="CAMAPI_Extensions_ICamApiExtensionLibraryBuild_Diagnostics"></a> Diagnostics

```csharp
ICamApiExtensionLibraryBuildDiagnosticList Diagnostics { get; }
```

#### Property Value

 [ICamApiExtensionLibraryBuildDiagnosticList](CAMAPI.Extensions.ICamApiExtensionLibraryBuildDiagnosticList.md)

### <a id="CAMAPI_Extensions_ICamApiExtensionLibraryBuild_LibraryPath"></a> LibraryPath

```csharp
string LibraryPath { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_ICamApiExtensionLibraryBuild_SettingsPath"></a> SettingsPath

```csharp
string SettingsPath { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_ICamApiExtensionLibraryBuild_State"></a> State

```csharp
TExtensionLibraryBuildState State { get; }
```

#### Property Value

 [TExtensionLibraryBuildState](CAMAPI.Extensions.TExtensionLibraryBuildState.md)

## Methods

### <a id="CAMAPI_Extensions_ICamApiExtensionLibraryBuild_Cancel_CAMAPI_ResultStatus_TResultStatus__"></a> Cancel\(out TResultStatus\)

```csharp
void Cancel(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_ICamApiExtensionLibraryBuild_WaitFor_System_Int32_"></a> WaitFor\(int\)

```csharp
bool WaitFor(int Timeout)
```

#### Parameters

`Timeout` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

