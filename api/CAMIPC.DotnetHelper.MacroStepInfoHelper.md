# <a id="CAMIPC_DotnetHelper_MacroStepInfoHelper"></a> Class MacroStepInfoHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcMacroStepInfo](CAMIPC.Macros.ICamIpcMacroStepInfo.md) (IPC mirror of ICamApiMacroStepInfo).

```csharp
public static class MacroStepInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MacroStepInfoHelper](CAMIPC.DotnetHelper.MacroStepInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_MacroStepInfoHelper_DisplayText_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroStepInfo__"></a> DisplayText\(ComWrapper<ICamIpcMacroStepInfo\>\)

Human-readable description of this step (may contain {N} placeholders for editable params)

```csharp
public static string DisplayText(this ComWrapper<ICamIpcMacroStepInfo> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroStepInfo](CAMIPC.Macros.ICamIpcMacroStepInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroStepInfoHelper_GetParam_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroStepInfo__System_Int32_"></a> GetParam\(ComWrapper<ICamIpcMacroStepInfo\>, int\)

Get editable parameter by index (0-based)

```csharp
public static ComWrapper<ICamIpcMacroStepParam> GetParam(this ComWrapper<ICamIpcMacroStepInfo> com, int index)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroStepInfo](CAMIPC.Macros.ICamIpcMacroStepInfo.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroStepParam](CAMIPC.Macros.ICamIpcMacroStepParam.md)\>

### <a id="CAMIPC_DotnetHelper_MacroStepInfoHelper_GroupCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroStepInfo__"></a> GroupCaption\(ComWrapper<ICamIpcMacroStepInfo\>\)

Optional UI grouping caption (empty for ungrouped steps)

```csharp
public static string GroupCaption(this ComWrapper<ICamIpcMacroStepInfo> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroStepInfo](CAMIPC.Macros.ICamIpcMacroStepInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroStepInfoHelper_ParamCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroStepInfo__"></a> ParamCount\(ComWrapper<ICamIpcMacroStepInfo\>\)

Number of editable parameters for this step

```csharp
public static int ParamCount(this ComWrapper<ICamIpcMacroStepInfo> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroStepInfo](CAMIPC.Macros.ICamIpcMacroStepInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

