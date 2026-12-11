# <a id="CAMAPI_DotnetHelper_ExtensionLibrarySettingsHelper"></a> Class ExtensionLibrarySettingsHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiExtensionLibrarySettings](CAMAPI.Extensions.ICamApiExtensionLibrarySettings.md)

```csharp
public static class ExtensionLibrarySettingsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionLibrarySettingsHelper](CAMAPI.DotnetHelper.ExtensionLibrarySettingsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionLibrarySettingsHelper_AddExtension_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibrarySettings__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__"></a> AddExtension\(ComWrapper<ICamApiExtensionLibrarySettings\>, ComWrapper<IExtensionTypeInfo\>\)

Add a copy of the description of an extension; throws when the library already has an extension with the same Id

```csharp
public static void AddExtension(this ComWrapper<ICamApiExtensionLibrarySettings> settingsCom, ComWrapper<IExtensionTypeInfo> typeInfoCom)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibrarySettings](CAMAPI.Extensions.ICamApiExtensionLibrarySettings.md)\>

`typeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionLibrarySettingsHelper_GetDescription_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibrarySettings__"></a> GetDescription\(ComWrapper<ICamApiExtensionLibrarySettings\>\)

Description of the library

```csharp
public static string GetDescription(this ComWrapper<ICamApiExtensionLibrarySettings> settingsCom)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibrarySettings](CAMAPI.Extensions.ICamApiExtensionLibrarySettings.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibrarySettingsHelper_GetExtensions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibrarySettings__"></a> GetExtensions\(ComWrapper<ICamApiExtensionLibrarySettings\>\)

Copy of the list of descriptions of the extensions of the library; its items are the descriptions of the library

```csharp
public static ComWrapper<IListExtensionTypeInfo> GetExtensions(this ComWrapper<ICamApiExtensionLibrarySettings> settingsCom)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibrarySettings](CAMAPI.Extensions.ICamApiExtensionLibrarySettings.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListExtensionTypeInfo](CAMAPI.Extensions.IListExtensionTypeInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionLibrarySettingsHelper_GetModulePath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibrarySettings__"></a> GetModulePath\(ComWrapper<ICamApiExtensionLibrarySettings\>\)

Path to the module of the library

```csharp
public static string GetModulePath(this ComWrapper<ICamApiExtensionLibrarySettings> settingsCom)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibrarySettings](CAMAPI.Extensions.ICamApiExtensionLibrarySettings.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibrarySettingsHelper_GetName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibrarySettings__"></a> GetName\(ComWrapper<ICamApiExtensionLibrarySettings\>\)

Name of the library

```csharp
public static string GetName(this ComWrapper<ICamApiExtensionLibrarySettings> settingsCom)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibrarySettings](CAMAPI.Extensions.ICamApiExtensionLibrarySettings.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibrarySettingsHelper_GetUnloadMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibrarySettings__"></a> GetUnloadMode\(ComWrapper<ICamApiExtensionLibrarySettings\>\)

When CAM unloads the library

```csharp
public static TExtensionUnloadMode GetUnloadMode(this ComWrapper<ICamApiExtensionLibrarySettings> settingsCom)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibrarySettings](CAMAPI.Extensions.ICamApiExtensionLibrarySettings.md)\>

#### Returns

 [TExtensionUnloadMode](CAMAPI.Extensions.TExtensionUnloadMode.md)

### <a id="CAMAPI_DotnetHelper_ExtensionLibrarySettingsHelper_LoadFromFile_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibrarySettings__System_String_"></a> LoadFromFile\(ComWrapper<ICamApiExtensionLibrarySettings\>, string\)

Replace the content with the settings file

```csharp
public static void LoadFromFile(this ComWrapper<ICamApiExtensionLibrarySettings> settingsCom, string filePath)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibrarySettings](CAMAPI.Extensions.ICamApiExtensionLibrarySettings.md)\>

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibrarySettingsHelper_RemoveExtension_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibrarySettings__System_String_"></a> RemoveExtension\(ComWrapper<ICamApiExtensionLibrarySettings\>, string\)

Remove the description of an extension by its Id; throws when the library has no such extension

```csharp
public static void RemoveExtension(this ComWrapper<ICamApiExtensionLibrarySettings> settingsCom, string extensionTypeId)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibrarySettings](CAMAPI.Extensions.ICamApiExtensionLibrarySettings.md)\>

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibrarySettingsHelper_SaveToFile_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibrarySettings__System_String_"></a> SaveToFile\(ComWrapper<ICamApiExtensionLibrarySettings\>, string\)

Write the content into the settings file

```csharp
public static void SaveToFile(this ComWrapper<ICamApiExtensionLibrarySettings> settingsCom, string filePath)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibrarySettings](CAMAPI.Extensions.ICamApiExtensionLibrarySettings.md)\>

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibrarySettingsHelper_SetDescription_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibrarySettings__System_String_"></a> SetDescription\(ComWrapper<ICamApiExtensionLibrarySettings\>, string\)

Set description of the library

```csharp
public static void SetDescription(this ComWrapper<ICamApiExtensionLibrarySettings> settingsCom, string value)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibrarySettings](CAMAPI.Extensions.ICamApiExtensionLibrarySettings.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibrarySettingsHelper_SetModulePath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibrarySettings__System_String_"></a> SetModulePath\(ComWrapper<ICamApiExtensionLibrarySettings\>, string\)

Set path to the module of the library; ${extensionJsonFolder} stands for the folder of the settings file

```csharp
public static void SetModulePath(this ComWrapper<ICamApiExtensionLibrarySettings> settingsCom, string value)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibrarySettings](CAMAPI.Extensions.ICamApiExtensionLibrarySettings.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibrarySettingsHelper_SetName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibrarySettings__System_String_"></a> SetName\(ComWrapper<ICamApiExtensionLibrarySettings\>, string\)

Set name of the library

```csharp
public static void SetName(this ComWrapper<ICamApiExtensionLibrarySettings> settingsCom, string value)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibrarySettings](CAMAPI.Extensions.ICamApiExtensionLibrarySettings.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLibrarySettingsHelper_SetUnloadMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionLibrarySettings__CAMAPI_Extensions_TExtensionUnloadMode_"></a> SetUnloadMode\(ComWrapper<ICamApiExtensionLibrarySettings\>, TExtensionUnloadMode\)

Set when CAM unloads the library; throws when the value is not one of [TExtensionUnloadMode](CAMAPI.Extensions.TExtensionUnloadMode.md)

```csharp
public static void SetUnloadMode(this ComWrapper<ICamApiExtensionLibrarySettings> settingsCom, TExtensionUnloadMode value)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionLibrarySettings](CAMAPI.Extensions.ICamApiExtensionLibrarySettings.md)\>

`value` [TExtensionUnloadMode](CAMAPI.Extensions.TExtensionUnloadMode.md)

