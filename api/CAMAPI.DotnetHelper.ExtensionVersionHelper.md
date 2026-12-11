# <a id="CAMAPI_DotnetHelper_ExtensionVersionHelper"></a> Class ExtensionVersionHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiExtensionVersion](CAMAPI.Extensions.ICamApiExtensionVersion.md)

```csharp
public static class ExtensionVersionHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionVersionHelper](CAMAPI.DotnetHelper.ExtensionVersionHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionVersionHelper_GetCompatible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionVersion__"></a> GetCompatible\(ComWrapper<ICamApiExtensionVersion\>\)

The store answered, when it wrote the version, that the version runs in this version of CAM

```csharp
public static bool GetCompatible(this ComWrapper<ICamApiExtensionVersion> versionCom)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersion](CAMAPI.Extensions.ICamApiExtensionVersion.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionVersionHelper_GetMinCamVersion_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionVersion__"></a> GetMinCamVersion\(ComWrapper<ICamApiExtensionVersion\>\)

Earliest version of CAM the version runs in; empty when the store does not know it

```csharp
public static string GetMinCamVersion(this ComWrapper<ICamApiExtensionVersion> versionCom)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersion](CAMAPI.Extensions.ICamApiExtensionVersion.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionVersionHelper_GetPrerelease_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionVersion__"></a> GetPrerelease\(ComWrapper<ICamApiExtensionVersion\>\)

The version is a prerelease

```csharp
public static bool GetPrerelease(this ComWrapper<ICamApiExtensionVersion> versionCom)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersion](CAMAPI.Extensions.ICamApiExtensionVersion.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionVersionHelper_GetPublishedAt_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionVersion__"></a> GetPublishedAt\(ComWrapper<ICamApiExtensionVersion\>\)

Date the version was published, in UTC

```csharp
public static DateTime GetPublishedAt(this ComWrapper<ICamApiExtensionVersion> versionCom)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersion](CAMAPI.Extensions.ICamApiExtensionVersion.md)\>

#### Returns

 [DateTime](https://learn.microsoft.com/dotnet/api/system.datetime)

### <a id="CAMAPI_DotnetHelper_ExtensionVersionHelper_GetReleaseNotes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionVersion__"></a> GetReleaseNotes\(ComWrapper<ICamApiExtensionVersion\>\)

What changed in the version, as the author wrote it

```csharp
public static string GetReleaseNotes(this ComWrapper<ICamApiExtensionVersion> versionCom)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersion](CAMAPI.Extensions.ICamApiExtensionVersion.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionVersionHelper_GetRequiresRestart_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionVersion__"></a> GetRequiresRestart\(ComWrapper<ICamApiExtensionVersion\>\)

CAM has to be restarted after the version is installed

```csharp
public static bool GetRequiresRestart(this ComWrapper<ICamApiExtensionVersion> versionCom)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersion](CAMAPI.Extensions.ICamApiExtensionVersion.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionVersionHelper_GetVersion_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionVersion__"></a> GetVersion\(ComWrapper<ICamApiExtensionVersion\>\)

Version of the library

```csharp
public static string GetVersion(this ComWrapper<ICamApiExtensionVersion> versionCom)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersion](CAMAPI.Extensions.ICamApiExtensionVersion.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionVersionHelper_GetWithdrawn_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionVersion__"></a> GetWithdrawn\(ComWrapper<ICamApiExtensionVersion\>\)

The store withdrew the version

```csharp
public static bool GetWithdrawn(this ComWrapper<ICamApiExtensionVersion> versionCom)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersion](CAMAPI.Extensions.ICamApiExtensionVersion.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionVersionHelper_SetCompatible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionVersion__System_Boolean_"></a> SetCompatible\(ComWrapper<ICamApiExtensionVersion\>, bool\)

Set whether the version runs in this version of CAM

```csharp
public static void SetCompatible(this ComWrapper<ICamApiExtensionVersion> versionCom, bool value)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersion](CAMAPI.Extensions.ICamApiExtensionVersion.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionVersionHelper_SetMinCamVersion_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionVersion__System_String_"></a> SetMinCamVersion\(ComWrapper<ICamApiExtensionVersion\>, string\)

Set earliest version of CAM the version runs in

```csharp
public static void SetMinCamVersion(this ComWrapper<ICamApiExtensionVersion> versionCom, string value)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersion](CAMAPI.Extensions.ICamApiExtensionVersion.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionVersionHelper_SetPrerelease_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionVersion__System_Boolean_"></a> SetPrerelease\(ComWrapper<ICamApiExtensionVersion\>, bool\)

Set whether the version is a prerelease

```csharp
public static void SetPrerelease(this ComWrapper<ICamApiExtensionVersion> versionCom, bool value)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersion](CAMAPI.Extensions.ICamApiExtensionVersion.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionVersionHelper_SetPublishedAt_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionVersion__System_DateTime_"></a> SetPublishedAt\(ComWrapper<ICamApiExtensionVersion\>, DateTime\)

Set date the version was published; a local date is converted to UTC

```csharp
public static void SetPublishedAt(this ComWrapper<ICamApiExtensionVersion> versionCom, DateTime value)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersion](CAMAPI.Extensions.ICamApiExtensionVersion.md)\>

`value` [DateTime](https://learn.microsoft.com/dotnet/api/system.datetime)

### <a id="CAMAPI_DotnetHelper_ExtensionVersionHelper_SetReleaseNotes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionVersion__System_String_"></a> SetReleaseNotes\(ComWrapper<ICamApiExtensionVersion\>, string\)

Set what changed in the version

```csharp
public static void SetReleaseNotes(this ComWrapper<ICamApiExtensionVersion> versionCom, string value)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersion](CAMAPI.Extensions.ICamApiExtensionVersion.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionVersionHelper_SetRequiresRestart_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionVersion__System_Boolean_"></a> SetRequiresRestart\(ComWrapper<ICamApiExtensionVersion\>, bool\)

Set whether CAM has to be restarted after the version is installed

```csharp
public static void SetRequiresRestart(this ComWrapper<ICamApiExtensionVersion> versionCom, bool value)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersion](CAMAPI.Extensions.ICamApiExtensionVersion.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionVersionHelper_SetVersion_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionVersion__System_String_"></a> SetVersion\(ComWrapper<ICamApiExtensionVersion\>, string\)

Set version of the library

```csharp
public static void SetVersion(this ComWrapper<ICamApiExtensionVersion> versionCom, string value)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersion](CAMAPI.Extensions.ICamApiExtensionVersion.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionVersionHelper_SetWithdrawn_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_ICamApiExtensionVersion__System_Boolean_"></a> SetWithdrawn\(ComWrapper<ICamApiExtensionVersion\>, bool\)

Set whether the store withdrew the version

```csharp
public static void SetWithdrawn(this ComWrapper<ICamApiExtensionVersion> versionCom, bool value)
```

#### Parameters

`versionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiExtensionVersion](CAMAPI.Extensions.ICamApiExtensionVersion.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

