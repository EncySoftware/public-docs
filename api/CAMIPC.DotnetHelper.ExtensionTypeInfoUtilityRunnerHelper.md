# <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoUtilityRunnerHelper"></a> Class ExtensionTypeInfoUtilityRunnerHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcExtensionTypeInfoUtilityRunner](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoUtilityRunner.md)

```csharp
public static class ExtensionTypeInfoUtilityRunnerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionTypeInfoUtilityRunnerHelper](CAMIPC.DotnetHelper.ExtensionTypeInfoUtilityRunnerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoUtilityRunnerHelper_GetFilterTypes_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtilityRunner__"></a> GetFilterTypes\(ComWrapper<ICamIpcExtensionTypeInfoUtilityRunner\>\)

Filter of the file selection window, for example "Scripts (*.py)|*.py"

```csharp
public static string GetFilterTypes(this ComWrapper<ICamIpcExtensionTypeInfoUtilityRunner> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoUtilityRunner](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoUtilityRunner.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoUtilityRunnerHelper_GetVisibleInEditor_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtilityRunner__"></a> GetVisibleInEditor\(ComWrapper<ICamIpcExtensionTypeInfoUtilityRunner\>\)

Runner is visible in utility editor

```csharp
public static bool GetVisibleInEditor(this ComWrapper<ICamIpcExtensionTypeInfoUtilityRunner> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoUtilityRunner](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoUtilityRunner.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoUtilityRunnerHelper_SetFilterTypes_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtilityRunner__System_String_"></a> SetFilterTypes\(ComWrapper<ICamIpcExtensionTypeInfoUtilityRunner\>, string\)

Set filter of the file selection window

```csharp
public static void SetFilterTypes(this ComWrapper<ICamIpcExtensionTypeInfoUtilityRunner> infoCom, string value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoUtilityRunner](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoUtilityRunner.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoUtilityRunnerHelper_SetVisibleInEditor_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtilityRunner__System_Boolean_"></a> SetVisibleInEditor\(ComWrapper<ICamIpcExtensionTypeInfoUtilityRunner\>, bool\)

Set whether runner is visible in utility editor

```csharp
public static void SetVisibleInEditor(this ComWrapper<ICamIpcExtensionTypeInfoUtilityRunner> infoCom, bool value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoUtilityRunner](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoUtilityRunner.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

