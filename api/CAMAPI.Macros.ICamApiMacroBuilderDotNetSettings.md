# <a id="CAMAPI_Macros_ICamApiMacroBuilderDotNetSettings"></a> Interface ICamApiMacroBuilderDotNetSettings

Namespace: [CAMAPI.Macros](CAMAPI.Macros.md)  
Assembly: CAMAPI.Macros.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("87E13D74-8067-4C72-8EB2-F79B3E33A561")]
public interface ICamApiMacroBuilderDotNetSettings : ICamApiMacroBuilderLanguageSettings
```

#### Implements

[ICamApiMacroBuilderLanguageSettings](CAMAPI.Macros.ICamApiMacroBuilderLanguageSettings.md)

## Properties

### <a id="CAMAPI_Macros_ICamApiMacroBuilderDotNetSettings_References"></a> References

```csharp
IListString References { get; set; }
```

#### Property Value

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_Macros_ICamApiMacroBuilderDotNetSettings_SDKVersion"></a> SDKVersion

```csharp
string SDKVersion { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Macros_ICamApiMacroBuilderDotNetSettings_TargetFramework"></a> TargetFramework

```csharp
string TargetFramework { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

