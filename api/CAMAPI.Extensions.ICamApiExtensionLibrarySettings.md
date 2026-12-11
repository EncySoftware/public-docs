# <a id="CAMAPI_Extensions_ICamApiExtensionLibrarySettings"></a> Interface ICamApiExtensionLibrarySettings

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[Guid("61F2A6A3-04CD-422D-8BED-A05659177B31")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiExtensionLibrarySettings
```

## Properties

### <a id="CAMAPI_Extensions_ICamApiExtensionLibrarySettings_Description"></a> Description

```csharp
string Description { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_ICamApiExtensionLibrarySettings_Extensions"></a> Extensions

```csharp
IListExtensionTypeInfo Extensions { get; }
```

#### Property Value

 [IListExtensionTypeInfo](CAMAPI.Extensions.IListExtensionTypeInfo.md)

### <a id="CAMAPI_Extensions_ICamApiExtensionLibrarySettings_ModulePath"></a> ModulePath

```csharp
string ModulePath { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_ICamApiExtensionLibrarySettings_Name"></a> Name

```csharp
string Name { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_ICamApiExtensionLibrarySettings_UnloadMode"></a> UnloadMode

```csharp
TExtensionUnloadMode UnloadMode { get; }
```

#### Property Value

 [TExtensionUnloadMode](CAMAPI.Extensions.TExtensionUnloadMode.md)

## Methods

### <a id="CAMAPI_Extensions_ICamApiExtensionLibrarySettings_AddExtension_CAMAPI_Extensions_IExtensionTypeInfo_CAMAPI_ResultStatus_TResultStatus__"></a> AddExtension\(IExtensionTypeInfo, out TResultStatus\)

```csharp
void AddExtension(IExtensionTypeInfo ExtensionTypeInfo, out TResultStatus ret)
```

#### Parameters

`ExtensionTypeInfo` [IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_ICamApiExtensionLibrarySettings_LoadFromFile_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> LoadFromFile\(string, out TResultStatus\)

```csharp
void LoadFromFile(string FilePath, out TResultStatus ret)
```

#### Parameters

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_ICamApiExtensionLibrarySettings_RemoveExtension_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> RemoveExtension\(string, out TResultStatus\)

```csharp
void RemoveExtension(string ExtensionTypeId, out TResultStatus ret)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_ICamApiExtensionLibrarySettings_SaveToFile_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SaveToFile\(string, out TResultStatus\)

```csharp
void SaveToFile(string FilePath, out TResultStatus ret)
```

#### Parameters

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_ICamApiExtensionLibrarySettings_SetUnloadMode_CAMAPI_Extensions_TExtensionUnloadMode_CAMAPI_ResultStatus_TResultStatus__"></a> SetUnloadMode\(TExtensionUnloadMode, out TResultStatus\)

```csharp
void SetUnloadMode(TExtensionUnloadMode Value, out TResultStatus ret)
```

#### Parameters

`Value` [TExtensionUnloadMode](CAMAPI.Extensions.TExtensionUnloadMode.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

