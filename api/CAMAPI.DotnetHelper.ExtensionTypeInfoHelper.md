# <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoHelper"></a> Class ExtensionTypeInfoHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)

```csharp
public static class ExtensionTypeInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionTypeInfoHelper](CAMAPI.DotnetHelper.ExtensionTypeInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoHelper_AsGeomCLDataConverter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__"></a> AsGeomCLDataConverter\(ComWrapper<IExtensionTypeInfo\>\)

Fields of a converter of CLData; null wrapper when the description is of another group

```csharp
public static ComWrapper<IExtensionTypeInfoGeomCLDataConverter> AsGeomCLDataConverter(this ComWrapper<IExtensionTypeInfo> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoGeomCLDataConverter](CAMAPI.Extensions.IExtensionTypeInfoGeomCLDataConverter.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoHelper_AsMainTab_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__"></a> AsMainTab\(ComWrapper<IExtensionTypeInfo\>\)

Fields of an extension of the main_tab group; null wrapper when the description is of another group

```csharp
public static ComWrapper<IExtensionTypeInfoMainTab> AsMainTab(this ComWrapper<IExtensionTypeInfo> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoMainTab](CAMAPI.Extensions.IExtensionTypeInfoMainTab.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoHelper_AsModelFormerItems_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__"></a> AsModelFormerItems\(ComWrapper<IExtensionTypeInfo\>\)

Fields of an extension of the model_former_items group; null wrapper when the description is of another group

```csharp
public static ComWrapper<IExtensionTypeInfoModelFormerItems> AsModelFormerItems(this ComWrapper<IExtensionTypeInfo> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoModelFormerItems](CAMAPI.Extensions.IExtensionTypeInfoModelFormerItems.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoHelper_AsUtility_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__"></a> AsUtility\(ComWrapper<IExtensionTypeInfo\>\)

Fields of a utility; null wrapper when the description is of another group

```csharp
public static ComWrapper<IExtensionTypeInfoUtility> AsUtility(this ComWrapper<IExtensionTypeInfo> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoUtility](CAMAPI.Extensions.IExtensionTypeInfoUtility.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoHelper_AsUtilityRunner_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__"></a> AsUtilityRunner\(ComWrapper<IExtensionTypeInfo\>\)

Fields of a utility runner; null wrapper when the description is of another group

```csharp
public static ComWrapper<IExtensionTypeInfoUtilityRunner> AsUtilityRunner(this ComWrapper<IExtensionTypeInfo> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoUtilityRunner](CAMAPI.Extensions.IExtensionTypeInfoUtilityRunner.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoHelper_Copy_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__"></a> Copy\(ComWrapper<IExtensionTypeInfo\>, ComWrapper<IExtensionTypeInfo\>\)

Copy all properties from source object

```csharp
public static void Copy(this ComWrapper<IExtensionTypeInfo> extCom, ComWrapper<IExtensionTypeInfo> source)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoHelper_EmptyValues_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__"></a> EmptyValues\(ComWrapper<IExtensionTypeInfo\>\)

Set values of private properties to default

```csharp
public static void EmptyValues(this ComWrapper<IExtensionTypeInfo> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoHelper_Group_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__"></a> Group\(ComWrapper<IExtensionTypeInfo\>\)

Group, that shows places where extension can be used

```csharp
public static string Group(this ComWrapper<IExtensionTypeInfo> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__"></a> Id\(ComWrapper<IExtensionTypeInfo\>\)

Unique identifier of extension in global list of extensions

```csharp
public static string Id(this ComWrapper<IExtensionTypeInfo> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoHelper_MaxApiVersion_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__"></a> MaxApiVersion\(ComWrapper<IExtensionTypeInfo\>\)

Max API version required to use this extension

```csharp
public static string MaxApiVersion(this ComWrapper<IExtensionTypeInfo> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoHelper_MinApiVersion_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__"></a> MinApiVersion\(ComWrapper<IExtensionTypeInfo\>\)

Min API version required to use this extension

```csharp
public static string MinApiVersion(this ComWrapper<IExtensionTypeInfo> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__"></a> Name\(ComWrapper<IExtensionTypeInfo\>\)

Name of extension

```csharp
public static string Name(this ComWrapper<IExtensionTypeInfo> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoHelper_Priority_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__"></a> Priority\(ComWrapper<IExtensionTypeInfo\>\)

Priority of the extension in its group by default, the field priority of the settings file: an extension with a
greater priority goes first

```csharp
public static int Priority(this ComWrapper<IExtensionTypeInfo> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoHelper_SetGroup_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__System_String_"></a> SetGroup\(ComWrapper<IExtensionTypeInfo\>, string\)

Set group that shows places where extension can be used

```csharp
public static void SetGroup(this ComWrapper<IExtensionTypeInfo> extCom, string value)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoHelper_SetId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__System_String_"></a> SetId\(ComWrapper<IExtensionTypeInfo\>, string\)

Set unique identifier of extension in global list of extensions

```csharp
public static void SetId(this ComWrapper<IExtensionTypeInfo> extCom, string value)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoHelper_SetMaxApiVersion_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__System_String_"></a> SetMaxApiVersion\(ComWrapper<IExtensionTypeInfo\>, string\)

Set max API version required to use this extension

```csharp
public static void SetMaxApiVersion(this ComWrapper<IExtensionTypeInfo> extCom, string value)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoHelper_SetMinApiVersion_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__System_String_"></a> SetMinApiVersion\(ComWrapper<IExtensionTypeInfo\>, string\)

Set min API version required to use this extension

```csharp
public static void SetMinApiVersion(this ComWrapper<IExtensionTypeInfo> extCom, string value)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoHelper_SetName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__System_String_"></a> SetName\(ComWrapper<IExtensionTypeInfo\>, string\)

Set name of extension

```csharp
public static void SetName(this ComWrapper<IExtensionTypeInfo> extCom, string value)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoHelper_SetPriority_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__System_Int32_"></a> SetPriority\(ComWrapper<IExtensionTypeInfo\>, int\)

Set priority of the extension in its group by default

```csharp
public static void SetPriority(this ComWrapper<IExtensionTypeInfo> extCom, int value)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoHelper_SetVersion_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__System_String_"></a> SetVersion\(ComWrapper<IExtensionTypeInfo\>, string\)

Set version of extension

```csharp
public static void SetVersion(this ComWrapper<IExtensionTypeInfo> extCom, string value)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoHelper_Update_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__System_String_"></a> Update\(ComWrapper<IExtensionTypeInfo\>, string\)

Update extension with new data from source

```csharp
public static void Update(this ComWrapper<IExtensionTypeInfo> extCom, string source)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

`source` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoHelper_Version_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfo__"></a> Version\(ComWrapper<IExtensionTypeInfo\>\)

Version of extension

```csharp
public static string Version(this ComWrapper<IExtensionTypeInfo> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

