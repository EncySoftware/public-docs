# <a id="CAMAPI_Macros_ICamApiMacroManager"></a> Interface ICamApiMacroManager

Namespace: [CAMAPI.Macros](CAMAPI.Macros.md)  
Assembly: CAMAPI.Macros.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("4A341EB9-E7D2-4CA2-B906-6049914F3717")]
public interface ICamApiMacroManager
```

## Properties

### <a id="CAMAPI_Macros_ICamApiMacroManager_Application"></a> Application

```csharp
object Application { get; set; }
```

#### Property Value

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="CAMAPI_Macros_ICamApiMacroManager_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Macros_ICamApiMacroManager_MacroBuilder"></a> MacroBuilder

```csharp
ICamApiMacroBuilder MacroBuilder { get; }
```

#### Property Value

 [ICamApiMacroBuilder](CAMAPI.Macros.ICamApiMacroBuilder.md)

### <a id="CAMAPI_Macros_ICamApiMacroManager_macro_System_Int32_"></a> macro\[int\]

```csharp
ICamApiMacroInfo macro[int Index] { get; }
```

#### Property Value

 [ICamApiMacroInfo](CAMAPI.Macros.ICamApiMacroInfo.md)

## Methods

### <a id="CAMAPI_Macros_ICamApiMacroManager_AddMacro_CAMAPI_Macros_ICamApiMacroInfo_CAMAPI_ResultStatus_TResultStatus__"></a> AddMacro\(ICamApiMacroInfo, out TResultStatus\)

```csharp
void AddMacro(ICamApiMacroInfo macro, out TResultStatus ret)
```

#### Parameters

`macro` [ICamApiMacroInfo](CAMAPI.Macros.ICamApiMacroInfo.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Macros_ICamApiMacroManager_CreateMacroInstance"></a> CreateMacroInstance\(\)

```csharp
ICamApiMacroInfo CreateMacroInstance()
```

#### Returns

 [ICamApiMacroInfo](CAMAPI.Macros.ICamApiMacroInfo.md)

### <a id="CAMAPI_Macros_ICamApiMacroManager_Execute_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> Execute\(string, string, out TResultStatus\)

```csharp
void Execute(string Id, string Params, out TResultStatus ret)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Params` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Macros_ICamApiMacroManager_ExportMacro_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> ExportMacro\(string, string, out TResultStatus\)

```csharp
void ExportMacro(string Id, string TargetPath, out TResultStatus ret)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`TargetPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Macros_ICamApiMacroManager_GetMacroById_System_String_"></a> GetMacroById\(string\)

```csharp
ICamApiMacroInfo GetMacroById(string Id)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiMacroInfo](CAMAPI.Macros.ICamApiMacroInfo.md)

### <a id="CAMAPI_Macros_ICamApiMacroManager_ImportMacro_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> ImportMacro\(string, out TResultStatus\)

```csharp
ICamApiMacroInfo ImportMacro(string SourcePath, out TResultStatus ret)
```

#### Parameters

`SourcePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiMacroInfo](CAMAPI.Macros.ICamApiMacroInfo.md)

### <a id="CAMAPI_Macros_ICamApiMacroManager_NotifyMacroStep_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> NotifyMacroStep\(int, out TResultStatus\)

```csharp
void NotifyMacroStep(int stepIndex, out TResultStatus ret)
```

#### Parameters

`stepIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Macros_ICamApiMacroManager_OpenInEditor_CAMAPI_Macros_ICamApiMacroInfo_CAMAPI_ResultStatus_TResultStatus__"></a> OpenInEditor\(ICamApiMacroInfo, out TResultStatus\)

```csharp
void OpenInEditor(ICamApiMacroInfo macro, out TResultStatus ret)
```

#### Parameters

`macro` [ICamApiMacroInfo](CAMAPI.Macros.ICamApiMacroInfo.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Macros_ICamApiMacroManager_RemoveMacro_System_String_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> RemoveMacro\(string, bool, out TResultStatus\)

```csharp
void RemoveMacro(string Id, bool DeleteSources, out TResultStatus ret)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DeleteSources` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

