# <a id="CAMAPI_Extensions_IExtensionLibraryInfo"></a> Interface IExtensionLibraryInfo

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[Guid("B018FDA7-28BA-409D-AEB1-A2B50A93E24C")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IExtensionLibraryInfo
```

## Properties

### <a id="CAMAPI_Extensions_IExtensionLibraryInfo_Author"></a> Author

```csharp
string Author { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionLibraryInfo_AvailableVersions"></a> AvailableVersions

```csharp
ICamApiExtensionVersionList AvailableVersions { get; }
```

#### Property Value

 [ICamApiExtensionVersionList](CAMAPI.Extensions.ICamApiExtensionVersionList.md)

### <a id="CAMAPI_Extensions_IExtensionLibraryInfo_Description"></a> Description

```csharp
string Description { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionLibraryInfo_ExtensionName"></a> ExtensionName

```csharp
string ExtensionName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionLibraryInfo_IconPath"></a> IconPath

```csharp
string IconPath { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionLibraryInfo_Id"></a> Id

```csharp
string Id { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionLibraryInfo_LicenseStatus"></a> LicenseStatus

```csharp
TExtensionLicenseStatus LicenseStatus { get; }
```

#### Property Value

 [TExtensionLicenseStatus](CAMAPI.Extensions.TExtensionLicenseStatus.md)

### <a id="CAMAPI_Extensions_IExtensionLibraryInfo_LoadEvents"></a> LoadEvents

```csharp
IListString LoadEvents { get; }
```

#### Property Value

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_Extensions_IExtensionLibraryInfo_LoaderType"></a> LoaderType

```csharp
TExtensionLoaderType LoaderType { get; }
```

#### Property Value

 [TExtensionLoaderType](CAMAPI.Extensions.TExtensionLoaderType.md)

### <a id="CAMAPI_Extensions_IExtensionLibraryInfo_ModulePath"></a> ModulePath

```csharp
string ModulePath { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionLibraryInfo_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionLibraryInfo_PackageId"></a> PackageId

```csharp
string PackageId { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionLibraryInfo_SettingsPath"></a> SettingsPath

```csharp
string SettingsPath { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionLibraryInfo_Tags"></a> Tags

```csharp
string Tags { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionLibraryInfo_UnloadMode"></a> UnloadMode

```csharp
TExtensionUnloadMode UnloadMode { get; }
```

#### Property Value

 [TExtensionUnloadMode](CAMAPI.Extensions.TExtensionUnloadMode.md)

### <a id="CAMAPI_Extensions_IExtensionLibraryInfo_Version"></a> Version

```csharp
string Version { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

