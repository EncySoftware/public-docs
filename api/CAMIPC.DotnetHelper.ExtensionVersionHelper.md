# <a id="CAMIPC_DotnetHelper_ExtensionVersionHelper"></a> Class ExtensionVersionHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)

```csharp
public static class ExtensionVersionHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionVersionHelper](CAMIPC.DotnetHelper.ExtensionVersionHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ExtensionVersionHelper_GetCompatible_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionVersion__"></a> GetCompatible\(ComWrapper<ICamIpcExtensionVersion\>\)

The store answered, when it wrote the version, that the version runs in this version of CAM

```csharp
public static bool GetCompatible(this ComWrapper<ICamIpcExtensionVersion> versionCom)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ExtensionVersionHelper_GetMinCamVersion_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionVersion__"></a> GetMinCamVersion\(ComWrapper<ICamIpcExtensionVersion\>\)

Earliest version of CAM the version runs in; empty when the store does not know it

```csharp
public static string GetMinCamVersion(this ComWrapper<ICamIpcExtensionVersion> versionCom)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionVersionHelper_GetPrerelease_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionVersion__"></a> GetPrerelease\(ComWrapper<ICamIpcExtensionVersion\>\)

The version is a prerelease

```csharp
public static bool GetPrerelease(this ComWrapper<ICamIpcExtensionVersion> versionCom)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ExtensionVersionHelper_GetPublishedAt_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionVersion__"></a> GetPublishedAt\(ComWrapper<ICamIpcExtensionVersion\>\)

Date the version was published, in UTC

```csharp
public static DateTime GetPublishedAt(this ComWrapper<ICamIpcExtensionVersion> versionCom)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)\>

#### Returns

 [DateTime](https://learn.microsoft.com/dotnet/api/system.datetime)

### <a id="CAMIPC_DotnetHelper_ExtensionVersionHelper_GetReleaseNotes_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionVersion__"></a> GetReleaseNotes\(ComWrapper<ICamIpcExtensionVersion\>\)

What changed in the version, as the author wrote it

```csharp
public static string GetReleaseNotes(this ComWrapper<ICamIpcExtensionVersion> versionCom)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionVersionHelper_GetRequiresRestart_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionVersion__"></a> GetRequiresRestart\(ComWrapper<ICamIpcExtensionVersion\>\)

CAM has to be restarted after the version is installed

```csharp
public static bool GetRequiresRestart(this ComWrapper<ICamIpcExtensionVersion> versionCom)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ExtensionVersionHelper_GetVersion_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionVersion__"></a> GetVersion\(ComWrapper<ICamIpcExtensionVersion\>\)

Version of the library

```csharp
public static string GetVersion(this ComWrapper<ICamIpcExtensionVersion> versionCom)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionVersionHelper_GetWithdrawn_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionVersion__"></a> GetWithdrawn\(ComWrapper<ICamIpcExtensionVersion\>\)

The store withdrew the version

```csharp
public static bool GetWithdrawn(this ComWrapper<ICamIpcExtensionVersion> versionCom)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ExtensionVersionHelper_SetCompatible_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionVersion__System_Boolean_"></a> SetCompatible\(ComWrapper<ICamIpcExtensionVersion\>, bool\)

Set whether the version runs in this version of CAM

```csharp
public static void SetCompatible(this ComWrapper<ICamIpcExtensionVersion> versionCom, bool value)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ExtensionVersionHelper_SetMinCamVersion_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionVersion__System_String_"></a> SetMinCamVersion\(ComWrapper<ICamIpcExtensionVersion\>, string\)

Set earliest version of CAM the version runs in

```csharp
public static void SetMinCamVersion(this ComWrapper<ICamIpcExtensionVersion> versionCom, string value)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionVersionHelper_SetPrerelease_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionVersion__System_Boolean_"></a> SetPrerelease\(ComWrapper<ICamIpcExtensionVersion\>, bool\)

Set whether the version is a prerelease

```csharp
public static void SetPrerelease(this ComWrapper<ICamIpcExtensionVersion> versionCom, bool value)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ExtensionVersionHelper_SetPublishedAt_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionVersion__System_DateTime_"></a> SetPublishedAt\(ComWrapper<ICamIpcExtensionVersion\>, DateTime\)

Set date the version was published; a local date is converted to UTC

```csharp
public static void SetPublishedAt(this ComWrapper<ICamIpcExtensionVersion> versionCom, DateTime value)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)\>

`value` [DateTime](https://learn.microsoft.com/dotnet/api/system.datetime)

### <a id="CAMIPC_DotnetHelper_ExtensionVersionHelper_SetReleaseNotes_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionVersion__System_String_"></a> SetReleaseNotes\(ComWrapper<ICamIpcExtensionVersion\>, string\)

Set what changed in the version

```csharp
public static void SetReleaseNotes(this ComWrapper<ICamIpcExtensionVersion> versionCom, string value)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionVersionHelper_SetRequiresRestart_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionVersion__System_Boolean_"></a> SetRequiresRestart\(ComWrapper<ICamIpcExtensionVersion\>, bool\)

Set whether CAM has to be restarted after the version is installed

```csharp
public static void SetRequiresRestart(this ComWrapper<ICamIpcExtensionVersion> versionCom, bool value)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ExtensionVersionHelper_SetVersion_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionVersion__System_String_"></a> SetVersion\(ComWrapper<ICamIpcExtensionVersion\>, string\)

Set version of the library

```csharp
public static void SetVersion(this ComWrapper<ICamIpcExtensionVersion> versionCom, string value)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionVersionHelper_SetWithdrawn_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionVersion__System_Boolean_"></a> SetWithdrawn\(ComWrapper<ICamIpcExtensionVersion\>, bool\)

Set whether the store withdrew the version

```csharp
public static void SetWithdrawn(this ComWrapper<ICamIpcExtensionVersion> versionCom, bool value)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionVersion](CAMIPC.ExtensionManager.ICamIpcExtensionVersion.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

