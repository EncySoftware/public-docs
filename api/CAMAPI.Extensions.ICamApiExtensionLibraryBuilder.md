# <a id="CAMAPI_Extensions_ICamApiExtensionLibraryBuilder"></a> Interface ICamApiExtensionLibraryBuilder

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("87EFFC8D-0577-4FB2-806A-8604D06B03DE")]
public interface ICamApiExtensionLibraryBuilder
```

## Properties

### <a id="CAMAPI_Extensions_ICamApiExtensionLibraryBuilder_OutputFolder"></a> OutputFolder

```csharp
string OutputFolder { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_ICamApiExtensionLibraryBuilder_ProjectPath"></a> ProjectPath

```csharp
string ProjectPath { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_Extensions_ICamApiExtensionLibraryBuilder_Run_CAMAPI_ResultStatus_TResultStatus__"></a> Run\(out TResultStatus\)

```csharp
ICamApiExtensionLibraryBuild Run(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiExtensionLibraryBuild](CAMAPI.Extensions.ICamApiExtensionLibraryBuild.md)

