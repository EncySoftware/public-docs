# <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoUtilityRunnerHelper"></a> Class ExtensionTypeInfoUtilityRunnerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [IExtensionTypeInfoUtilityRunner](CAMAPI.Extensions.IExtensionTypeInfoUtilityRunner.md)

```csharp
public static class ExtensionTypeInfoUtilityRunnerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionTypeInfoUtilityRunnerHelper](CAMAPI.DotnetHelper.ExtensionTypeInfoUtilityRunnerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoUtilityRunnerHelper_GetFilterTypes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoUtilityRunner__"></a> GetFilterTypes\(ComWrapper<IExtensionTypeInfoUtilityRunner\>\)

Filter of the file selection window, for example "Scripts (*.py)|*.py"

```csharp
public static string GetFilterTypes(this ComWrapper<IExtensionTypeInfoUtilityRunner> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoUtilityRunner](CAMAPI.Extensions.IExtensionTypeInfoUtilityRunner.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoUtilityRunnerHelper_GetVisibleInEditor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoUtilityRunner__"></a> GetVisibleInEditor\(ComWrapper<IExtensionTypeInfoUtilityRunner\>\)

Runner is visible in utility editor

```csharp
public static bool GetVisibleInEditor(this ComWrapper<IExtensionTypeInfoUtilityRunner> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoUtilityRunner](CAMAPI.Extensions.IExtensionTypeInfoUtilityRunner.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoUtilityRunnerHelper_SetFilterTypes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoUtilityRunner__System_String_"></a> SetFilterTypes\(ComWrapper<IExtensionTypeInfoUtilityRunner\>, string\)

Set filter of the file selection window

```csharp
public static void SetFilterTypes(this ComWrapper<IExtensionTypeInfoUtilityRunner> infoCom, string value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoUtilityRunner](CAMAPI.Extensions.IExtensionTypeInfoUtilityRunner.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoUtilityRunnerHelper_SetVisibleInEditor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoUtilityRunner__System_Boolean_"></a> SetVisibleInEditor\(ComWrapper<IExtensionTypeInfoUtilityRunner\>, bool\)

Set whether runner is visible in utility editor

```csharp
public static void SetVisibleInEditor(this ComWrapper<IExtensionTypeInfoUtilityRunner> infoCom, bool value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoUtilityRunner](CAMAPI.Extensions.IExtensionTypeInfoUtilityRunner.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

