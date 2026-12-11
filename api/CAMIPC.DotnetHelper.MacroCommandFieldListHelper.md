# <a id="CAMIPC_DotnetHelper_MacroCommandFieldListHelper"></a> Class MacroCommandFieldListHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcMacroCommandFieldList](CAMIPC.Macros.ICamIpcMacroCommandFieldList.md) — the read-only list of
field descriptors returned by the command schema.

```csharp
public static class MacroCommandFieldListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MacroCommandFieldListHelper](CAMIPC.DotnetHelper.MacroCommandFieldListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_MacroCommandFieldListHelper_Fields_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandFieldList__"></a> Fields\(ComWrapper<ICamIpcMacroCommandFieldList\>\)

Read the whole list into memory in one pass.

```csharp
public static IReadOnlyList<MacroCommandField> Fields(this ComWrapper<ICamIpcMacroCommandFieldList> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandFieldList](CAMIPC.Macros.ICamIpcMacroCommandFieldList.md)\>

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[MacroCommandField](CAMIPC.DotnetHelper.MacroCommandField.md)\>

### <a id="CAMIPC_DotnetHelper_MacroCommandFieldListHelper_GetCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandFieldList__"></a> GetCount\(ComWrapper<ICamIpcMacroCommandFieldList\>\)

```csharp
public static int GetCount(this ComWrapper<ICamIpcMacroCommandFieldList> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandFieldList](CAMIPC.Macros.ICamIpcMacroCommandFieldList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_MacroCommandFieldListHelper_GetFieldType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandFieldList__System_Int32_"></a> GetFieldType\(ComWrapper<ICamIpcMacroCommandFieldList\>, int\)

```csharp
public static TMacroCommandParamType GetFieldType(this ComWrapper<ICamIpcMacroCommandFieldList> com, int index)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandFieldList](CAMIPC.Macros.ICamIpcMacroCommandFieldList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TMacroCommandParamType](CAMAPI.Macros.TMacroCommandParamType.md)

### <a id="CAMIPC_DotnetHelper_MacroCommandFieldListHelper_GetKey_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandFieldList__System_Int32_"></a> GetKey\(ComWrapper<ICamIpcMacroCommandFieldList\>, int\)

```csharp
public static string GetKey(this ComWrapper<ICamIpcMacroCommandFieldList> com, int index)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandFieldList](CAMIPC.Macros.ICamIpcMacroCommandFieldList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroCommandFieldListHelper_GetRequired_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandFieldList__System_Int32_"></a> GetRequired\(ComWrapper<ICamIpcMacroCommandFieldList\>, int\)

```csharp
public static bool GetRequired(this ComWrapper<ICamIpcMacroCommandFieldList> com, int index)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandFieldList](CAMIPC.Macros.ICamIpcMacroCommandFieldList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

