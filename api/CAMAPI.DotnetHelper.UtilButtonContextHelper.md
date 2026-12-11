# <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper"></a> Class UtilButtonContextHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)

```csharp
public static class UtilButtonContextHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[UtilButtonContextHelper](CAMAPI.DotnetHelper.UtilButtonContextHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_Description_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__"></a> Description\(ComWrapper<IUtilButtonContext\>\)

Description of utility

```csharp
public static string Description(this ComWrapper<IUtilButtonContext> utilCom)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_Enabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__"></a> Enabled\(ComWrapper<IUtilButtonContext\>\)

Visibility of utility button

```csharp
public static bool Enabled(this ComWrapper<IUtilButtonContext> utilCom)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_Hint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__"></a> Hint\(ComWrapper<IUtilButtonContext\>\)

Hint text of utility button

```csharp
public static string Hint(this ComWrapper<IUtilButtonContext> utilCom)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_HintText_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__"></a> HintText\(ComWrapper<IUtilButtonContext\>\)

Text of hint window of utility button

```csharp
public static string HintText(this ComWrapper<IUtilButtonContext> utilCom)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_HintTitle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__"></a> HintTitle\(ComWrapper<IUtilButtonContext\>\)

Title of hint window of utility button

```csharp
public static string HintTitle(this ComWrapper<IUtilButtonContext> utilCom)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_IconId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__"></a> IconId\(ComWrapper<IUtilButtonContext\>\)

Identifier for icon, if utility is internal

```csharp
public static int IconId(this ComWrapper<IUtilButtonContext> utilCom)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_IconPath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__"></a> IconPath\(ComWrapper<IUtilButtonContext\>\)

Icon of utility button

```csharp
public static string IconPath(this ComWrapper<IUtilButtonContext> utilCom)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_LoadInfo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__"></a> LoadInfo\(ComWrapper<IUtilButtonContext\>\)

Additional information about loading utility module

```csharp
public static string LoadInfo(this ComWrapper<IUtilButtonContext> utilCom)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_LoaderExtensionIdent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__"></a> LoaderExtensionIdent\(ComWrapper<IUtilButtonContext\>\)

Identifier of extension, which is used to load and execute utility

```csharp
public static string LoaderExtensionIdent(this ComWrapper<IUtilButtonContext> utilCom)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_ModulePath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__"></a> ModulePath\(ComWrapper<IUtilButtonContext\>\)

Path to executable file

```csharp
public static string ModulePath(this ComWrapper<IUtilButtonContext> utilCom)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__"></a> Name\(ComWrapper<IUtilButtonContext\>\)

Name of utility

```csharp
public static string Name(this ComWrapper<IUtilButtonContext> utilCom)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_SetDescription_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__System_String_"></a> SetDescription\(ComWrapper<IUtilButtonContext\>, string\)

```csharp
public static void SetDescription(this ComWrapper<IUtilButtonContext> utilCom, string description)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

`description` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_SetEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__System_Boolean_"></a> SetEnabled\(ComWrapper<IUtilButtonContext\>, bool\)

```csharp
public static void SetEnabled(this ComWrapper<IUtilButtonContext> utilCom, bool value)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_SetHint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__System_String_"></a> SetHint\(ComWrapper<IUtilButtonContext\>, string\)

```csharp
public static void SetHint(this ComWrapper<IUtilButtonContext> utilCom, string hint)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

`hint` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_SetHintText_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__System_String_"></a> SetHintText\(ComWrapper<IUtilButtonContext\>, string\)

```csharp
public static void SetHintText(this ComWrapper<IUtilButtonContext> utilCom, string text)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

`text` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_SetHintTitle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__System_String_"></a> SetHintTitle\(ComWrapper<IUtilButtonContext\>, string\)

```csharp
public static void SetHintTitle(this ComWrapper<IUtilButtonContext> utilCom, string title)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

`title` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_SetIconId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__System_Int32_"></a> SetIconId\(ComWrapper<IUtilButtonContext\>, int\)

```csharp
public static void SetIconId(this ComWrapper<IUtilButtonContext> utilCom, int id)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

`id` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_SetIconPath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__System_String_"></a> SetIconPath\(ComWrapper<IUtilButtonContext\>, string\)

```csharp
public static void SetIconPath(this ComWrapper<IUtilButtonContext> utilCom, string path)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

`path` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_SetLoadInfo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__System_String_"></a> SetLoadInfo\(ComWrapper<IUtilButtonContext\>, string\)

```csharp
public static void SetLoadInfo(this ComWrapper<IUtilButtonContext> utilCom, string info)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

`info` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_SetLoaderExtensionIdent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__System_String_"></a> SetLoaderExtensionIdent\(ComWrapper<IUtilButtonContext\>, string\)

```csharp
public static void SetLoaderExtensionIdent(this ComWrapper<IUtilButtonContext> utilCom, string ident)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

`ident` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_SetModulePath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__System_String_"></a> SetModulePath\(ComWrapper<IUtilButtonContext\>, string\)

```csharp
public static void SetModulePath(this ComWrapper<IUtilButtonContext> utilCom, string path)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

`path` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_SetName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__System_String_"></a> SetName\(ComWrapper<IUtilButtonContext\>, string\)

```csharp
public static void SetName(this ComWrapper<IUtilButtonContext> utilCom, string name)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_SetUid_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__System_String_"></a> SetUid\(ComWrapper<IUtilButtonContext\>, string\)

```csharp
public static void SetUid(this ComWrapper<IUtilButtonContext> utilCom, string uid)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

`uid` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_Uid_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__"></a> Uid\(ComWrapper<IUtilButtonContext\>\)

Unique ident of utility

```csharp
public static string Uid(this ComWrapper<IUtilButtonContext> utilCom)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_UtilButtonContextHelper_Visible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Utilities_IUtilButtonContext__"></a> Visible\(ComWrapper<IUtilButtonContext\>\)

Whether the utility button is visible (currently mirrors Enabled)

```csharp
public static bool Visible(this ComWrapper<IUtilButtonContext> utilCom)
```

#### Parameters

`utilCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IUtilButtonContext](CAMAPI.Utilities.IUtilButtonContext.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

