# <a id="CAMIPC_DotnetHelper_MacroStepParamHelper"></a> Class MacroStepParamHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcMacroStepParam](CAMIPC.Macros.ICamIpcMacroStepParam.md) (IPC mirror of ICamApiMacroStepParam).

```csharp
public static class MacroStepParamHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MacroStepParamHelper](CAMIPC.DotnetHelper.MacroStepParamHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_MacroStepParamHelper_DefaultValue_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroStepParam__"></a> DefaultValue\(ComWrapper<ICamIpcMacroStepParam\>\)

Default value recorded at macro creation time

```csharp
public static string DefaultValue(this ComWrapper<ICamIpcMacroStepParam> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroStepParam](CAMIPC.Macros.ICamIpcMacroStepParam.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroStepParamHelper_Key_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroStepParam__"></a> Key\(ComWrapper<ICamIpcMacroStepParam\>\)

Key used as dictionary key in the params JSON passed to Execute (e.g. "value")

```csharp
public static string Key(this ComWrapper<ICamIpcMacroStepParam> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroStepParam](CAMIPC.Macros.ICamIpcMacroStepParam.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroStepParamHelper_LabelText_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroStepParam__"></a> LabelText\(ComWrapper<ICamIpcMacroStepParam\>\)

Human-readable label for the parameter

```csharp
public static string LabelText(this ComWrapper<ICamIpcMacroStepParam> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroStepParam](CAMIPC.Macros.ICamIpcMacroStepParam.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroStepParamHelper_ParamType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroStepParam__"></a> ParamType\(ComWrapper<ICamIpcMacroStepParam\>\)

Type of the parameter value

```csharp
public static TMacroCommandParamType ParamType(this ComWrapper<ICamIpcMacroStepParam> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroStepParam](CAMIPC.Macros.ICamIpcMacroStepParam.md)\>

#### Returns

 [TMacroCommandParamType](CAMAPI.Macros.TMacroCommandParamType.md)

### <a id="CAMIPC_DotnetHelper_MacroStepParamHelper_Required_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroStepParam__"></a> Required\(ComWrapper<ICamIpcMacroStepParam\>\)

True if the user must supply a value before the macro can run (default was JSON null/absent)

```csharp
public static bool Required(this ComWrapper<ICamIpcMacroStepParam> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroStepParam](CAMIPC.Macros.ICamIpcMacroStepParam.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MacroStepParamHelper_ValuesString_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroStepParam__"></a> ValuesString\(ComWrapper<ICamIpcMacroStepParam\>\)

Semicolon-separated list of allowed values (empty = free-form)

```csharp
public static string ValuesString(this ComWrapper<ICamIpcMacroStepParam> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroStepParam](CAMIPC.Macros.ICamIpcMacroStepParam.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

