# <a id="CAMAPI_DotnetHelper_MacroManagerHelper"></a> Class MacroManagerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMacroManager](CAMAPI.Macros.ICamApiMacroManager.md)

```csharp
public static class MacroManagerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MacroManagerHelper](CAMAPI.DotnetHelper.MacroManagerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MacroManagerHelper_Execute_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Macros_ICamApiMacroManager__System_String_System_String_"></a> Execute\(ComWrapper<ICamApiMacroManager\>, string, string\)

Execute macro by id

```csharp
public static void Execute(this ComWrapper<ICamApiMacroManager> macroManagerCom, string id, string paramsJson = "")
```

#### Parameters

`macroManagerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMacroManager](CAMAPI.Macros.ICamApiMacroManager.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`paramsJson` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MacroManagerHelper_ExportMacro_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Macros_ICamApiMacroManager__System_String_System_String_"></a> ExportMacro\(ComWrapper<ICamApiMacroManager\>, string, string\)

Export the macro with the given id into a self-contained .dmcr archive at <code class="paramref">targetPath</code>.

```csharp
public static void ExportMacro(this ComWrapper<ICamApiMacroManager> macroManagerCom, string id, string targetPath)
```

#### Parameters

`macroManagerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMacroManager](CAMAPI.Macros.ICamApiMacroManager.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`targetPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MacroManagerHelper_ImportMacro_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Macros_ICamApiMacroManager__System_String_"></a> ImportMacro\(ComWrapper<ICamApiMacroManager\>, string\)

Import a macro from a .dmcr archive at <code class="paramref">sourcePath</code> (overwrites any macro with the
same id). Returns the registered macro.

```csharp
public static ComWrapper<ICamApiMacroInfo> ImportMacro(this ComWrapper<ICamApiMacroManager> macroManagerCom, string sourcePath)
```

#### Parameters

`macroManagerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMacroManager](CAMAPI.Macros.ICamApiMacroManager.md)\>

`sourcePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMacroInfo](CAMAPI.Macros.ICamApiMacroInfo.md)\>

### <a id="CAMAPI_DotnetHelper_MacroManagerHelper_NotifyMacroStep_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Macros_ICamApiMacroManager__System_Int32_"></a> NotifyMacroStep\(ComWrapper<ICamApiMacroManager\>, int\)

Notify macro manager that playback reached the given step index (0-based)

```csharp
public static void NotifyMacroStep(this ComWrapper<ICamApiMacroManager> macroManagerCom, int stepIndex)
```

#### Parameters

`macroManagerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMacroManager](CAMAPI.Macros.ICamApiMacroManager.md)\>

`stepIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

