# <a id="CAMIPC_DotnetHelper_MacroManagerHelper"></a> Class MacroManagerHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcMacroManager](CAMIPC.Macros.ICamIpcMacroManager.md) (IPC mirror of ICamApiMacroManager).

```csharp
public static class MacroManagerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MacroManagerHelper](CAMIPC.DotnetHelper.MacroManagerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_MacroManagerHelper_AddMacro_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroManager__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroInfo__"></a> AddMacro\(ComWrapper<ICamIpcMacroManager\>, ComWrapper<ICamIpcMacroInfo\>\)

Register a prebuilt macro in the system.

```csharp
public static void AddMacro(this ComWrapper<ICamIpcMacroManager> managerCom, ComWrapper<ICamIpcMacroInfo> macro)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroManager](CAMIPC.Macros.ICamIpcMacroManager.md)\>

`macro` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)\>

### <a id="CAMIPC_DotnetHelper_MacroManagerHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroManager__"></a> Count\(ComWrapper<ICamIpcMacroManager\>\)

Number of macros registered in the system

```csharp
public static int Count(this ComWrapper<ICamIpcMacroManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroManager](CAMIPC.Macros.ICamIpcMacroManager.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_MacroManagerHelper_CreateMacroInstance_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroManager__"></a> CreateMacroInstance\(ComWrapper<ICamIpcMacroManager\>\)

Create a new empty macro instance (fill it and pass to AddMacro).

```csharp
public static ComWrapper<ICamIpcMacroInfo> CreateMacroInstance(this ComWrapper<ICamIpcMacroManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroManager](CAMIPC.Macros.ICamIpcMacroManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)\>

### <a id="CAMIPC_DotnetHelper_MacroManagerHelper_Execute_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroManager__System_String_System_String_"></a> Execute\(ComWrapper<ICamIpcMacroManager\>, string, string\)

Execute macro by id. <code class="paramref">paramsJson</code> is a JSON dictionary of user-overridden
values: {"stepIndex": {"key": "value"}} (empty = run with recorded defaults).

```csharp
public static void Execute(this ComWrapper<ICamIpcMacroManager> managerCom, string id, string paramsJson = "")
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroManager](CAMIPC.Macros.ICamIpcMacroManager.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`paramsJson` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroManagerHelper_ExportMacro_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroManager__System_String_System_String_"></a> ExportMacro\(ComWrapper<ICamIpcMacroManager\>, string, string\)

Export the macro with the given id into a self-contained .dmcr archive at <code class="paramref">targetPath</code>.

```csharp
public static void ExportMacro(this ComWrapper<ICamIpcMacroManager> managerCom, string id, string targetPath)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroManager](CAMIPC.Macros.ICamIpcMacroManager.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`targetPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroManagerHelper_GetMacro_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroManager__System_Int32_"></a> GetMacro\(ComWrapper<ICamIpcMacroManager\>, int\)

Get macro metadata by its index (0-based)

```csharp
public static ComWrapper<ICamIpcMacroInfo> GetMacro(this ComWrapper<ICamIpcMacroManager> managerCom, int index)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroManager](CAMIPC.Macros.ICamIpcMacroManager.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)\>

### <a id="CAMIPC_DotnetHelper_MacroManagerHelper_GetMacroBuilder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroManager__"></a> GetMacroBuilder\(ComWrapper<ICamIpcMacroManager\>\)

The macro builder (create settings, feed commands, build).

```csharp
public static ComWrapper<ICamIpcMacroBuilder> GetMacroBuilder(this ComWrapper<ICamIpcMacroManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroManager](CAMIPC.Macros.ICamIpcMacroManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroBuilder](CAMIPC.Macros.ICamIpcMacroBuilder.md)\>

### <a id="CAMIPC_DotnetHelper_MacroManagerHelper_GetMacroById_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroManager__System_String_"></a> GetMacroById\(ComWrapper<ICamIpcMacroManager\>, string\)

Get macro metadata by its unique ident

```csharp
public static ComWrapper<ICamIpcMacroInfo> GetMacroById(this ComWrapper<ICamIpcMacroManager> managerCom, string id)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroManager](CAMIPC.Macros.ICamIpcMacroManager.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)\>

### <a id="CAMIPC_DotnetHelper_MacroManagerHelper_ImportMacro_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroManager__System_String_"></a> ImportMacro\(ComWrapper<ICamIpcMacroManager\>, string\)

Import a macro from a .dmcr archive (overwrites any macro with the same id). Returns the registered macro.

```csharp
public static ComWrapper<ICamIpcMacroInfo> ImportMacro(this ComWrapper<ICamIpcMacroManager> managerCom, string sourcePath)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroManager](CAMIPC.Macros.ICamIpcMacroManager.md)\>

`sourcePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)\>

### <a id="CAMIPC_DotnetHelper_MacroManagerHelper_NotifyMacroStep_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroManager__System_Int32_"></a> NotifyMacroStep\(ComWrapper<ICamIpcMacroManager\>, int\)

```csharp
public static void NotifyMacroStep(this ComWrapper<ICamIpcMacroManager> managerCom, int stepIndex)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroManager](CAMIPC.Macros.ICamIpcMacroManager.md)\>

`stepIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_MacroManagerHelper_OpenInEditor_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroManager__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroInfo__"></a> OpenInEditor\(ComWrapper<ICamIpcMacroManager\>, ComWrapper<ICamIpcMacroInfo\>\)

```csharp
public static void OpenInEditor(this ComWrapper<ICamIpcMacroManager> managerCom, ComWrapper<ICamIpcMacroInfo> macro)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroManager](CAMIPC.Macros.ICamIpcMacroManager.md)\>

`macro` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)\>

### <a id="CAMIPC_DotnetHelper_MacroManagerHelper_RemoveMacro_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroManager__System_String_System_Boolean_"></a> RemoveMacro\(ComWrapper<ICamIpcMacroManager\>, string, bool\)

```csharp
public static void RemoveMacro(this ComWrapper<ICamIpcMacroManager> managerCom, string id, bool deleteSources)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroManager](CAMIPC.Macros.ICamIpcMacroManager.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`deleteSources` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

