# <a id="CAMIPC_DotnetHelper_ExtensionLibrarySettingsHelper"></a> Class ExtensionLibrarySettingsHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcExtensionLibrarySettings](CAMIPC.ExtensionManager.ICamIpcExtensionLibrarySettings.md)

```csharp
public static class ExtensionLibrarySettingsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionLibrarySettingsHelper](CAMIPC.DotnetHelper.ExtensionLibrarySettingsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ExtensionLibrarySettingsHelper_AddExtension_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeInfo__"></a> AddExtension\(ComWrapper<ICamIpcExtensionLibrarySettings\>, ComWrapper<IIpcExtensionTypeInfo\>\)

Add a copy of the description of an extension; throws when the library already has an extension with the same Id

```csharp
public static void AddExtension(this ComWrapper<ICamIpcExtensionLibrarySettings> settingsCom, ComWrapper<IIpcExtensionTypeInfo> typeInfoCom)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibrarySettings](CAMIPC.ExtensionManager.ICamIpcExtensionLibrarySettings.md)\>

`typeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionLibrarySettingsHelper_GetDescription_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings__"></a> GetDescription\(ComWrapper<ICamIpcExtensionLibrarySettings\>\)

Description of the library

```csharp
public static string GetDescription(this ComWrapper<ICamIpcExtensionLibrarySettings> settingsCom)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibrarySettings](CAMIPC.ExtensionManager.ICamIpcExtensionLibrarySettings.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibrarySettingsHelper_GetExtensions_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings__"></a> GetExtensions\(ComWrapper<ICamIpcExtensionLibrarySettings\>\)

Copy of the list of descriptions of the extensions of the library; its items are the descriptions of the library

```csharp
public static ComWrapper<IIpcListExtensionTypeInfo> GetExtensions(this ComWrapper<ICamIpcExtensionLibrarySettings> settingsCom)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibrarySettings](CAMIPC.ExtensionManager.ICamIpcExtensionLibrarySettings.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcListExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcListExtensionTypeInfo.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionLibrarySettingsHelper_GetModulePath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings__"></a> GetModulePath\(ComWrapper<ICamIpcExtensionLibrarySettings\>\)

Path to the module of the library

```csharp
public static string GetModulePath(this ComWrapper<ICamIpcExtensionLibrarySettings> settingsCom)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibrarySettings](CAMIPC.ExtensionManager.ICamIpcExtensionLibrarySettings.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibrarySettingsHelper_GetName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings__"></a> GetName\(ComWrapper<ICamIpcExtensionLibrarySettings\>\)

Name of the library

```csharp
public static string GetName(this ComWrapper<ICamIpcExtensionLibrarySettings> settingsCom)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibrarySettings](CAMIPC.ExtensionManager.ICamIpcExtensionLibrarySettings.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibrarySettingsHelper_GetUnloadMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings__"></a> GetUnloadMode\(ComWrapper<ICamIpcExtensionLibrarySettings\>\)

When CAM unloads the library

```csharp
public static TExtensionUnloadMode GetUnloadMode(this ComWrapper<ICamIpcExtensionLibrarySettings> settingsCom)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibrarySettings](CAMIPC.ExtensionManager.ICamIpcExtensionLibrarySettings.md)\>

#### Returns

 [TExtensionUnloadMode](CAMAPI.Extensions.TExtensionUnloadMode.md)

### <a id="CAMIPC_DotnetHelper_ExtensionLibrarySettingsHelper_LoadFromFile_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings__System_String_"></a> LoadFromFile\(ComWrapper<ICamIpcExtensionLibrarySettings\>, string\)

Replace the content with the settings file

```csharp
public static void LoadFromFile(this ComWrapper<ICamIpcExtensionLibrarySettings> settingsCom, string filePath)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibrarySettings](CAMIPC.ExtensionManager.ICamIpcExtensionLibrarySettings.md)\>

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibrarySettingsHelper_RemoveExtension_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings__System_String_"></a> RemoveExtension\(ComWrapper<ICamIpcExtensionLibrarySettings\>, string\)

Remove the description of an extension by its Id; throws when the library has no such extension

```csharp
public static void RemoveExtension(this ComWrapper<ICamIpcExtensionLibrarySettings> settingsCom, string extensionTypeId)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibrarySettings](CAMIPC.ExtensionManager.ICamIpcExtensionLibrarySettings.md)\>

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibrarySettingsHelper_SaveToFile_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings__System_String_"></a> SaveToFile\(ComWrapper<ICamIpcExtensionLibrarySettings\>, string\)

Write the content into the settings file

```csharp
public static void SaveToFile(this ComWrapper<ICamIpcExtensionLibrarySettings> settingsCom, string filePath)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibrarySettings](CAMIPC.ExtensionManager.ICamIpcExtensionLibrarySettings.md)\>

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibrarySettingsHelper_SetDescription_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings__System_String_"></a> SetDescription\(ComWrapper<ICamIpcExtensionLibrarySettings\>, string\)

Set description of the library

```csharp
public static void SetDescription(this ComWrapper<ICamIpcExtensionLibrarySettings> settingsCom, string value)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibrarySettings](CAMIPC.ExtensionManager.ICamIpcExtensionLibrarySettings.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibrarySettingsHelper_SetModulePath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings__System_String_"></a> SetModulePath\(ComWrapper<ICamIpcExtensionLibrarySettings\>, string\)

Set path to the module of the library; ${extensionJsonFolder} stands for the folder of the settings file

```csharp
public static void SetModulePath(this ComWrapper<ICamIpcExtensionLibrarySettings> settingsCom, string value)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibrarySettings](CAMIPC.ExtensionManager.ICamIpcExtensionLibrarySettings.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibrarySettingsHelper_SetName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings__System_String_"></a> SetName\(ComWrapper<ICamIpcExtensionLibrarySettings\>, string\)

Set name of the library

```csharp
public static void SetName(this ComWrapper<ICamIpcExtensionLibrarySettings> settingsCom, string value)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibrarySettings](CAMIPC.ExtensionManager.ICamIpcExtensionLibrarySettings.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionLibrarySettingsHelper_SetUnloadMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings__CAMAPI_Extensions_TExtensionUnloadMode_"></a> SetUnloadMode\(ComWrapper<ICamIpcExtensionLibrarySettings\>, TExtensionUnloadMode\)

Set when CAM unloads the library

```csharp
public static void SetUnloadMode(this ComWrapper<ICamIpcExtensionLibrarySettings> settingsCom, TExtensionUnloadMode value)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionLibrarySettings](CAMIPC.ExtensionManager.ICamIpcExtensionLibrarySettings.md)\>

`value` [TExtensionUnloadMode](CAMAPI.Extensions.TExtensionUnloadMode.md)

