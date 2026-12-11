# <a id="CAMAPI_Macros_ICamApiMacroInfo"></a> Interface ICamApiMacroInfo

Namespace: [CAMAPI.Macros](CAMAPI.Macros.md)  
Assembly: CAMAPI.Macros.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("F80B27B2-2357-464C-A58E-030F74D4E2F2")]
public interface ICamApiMacroInfo
```

## Properties

### <a id="CAMAPI_Macros_ICamApiMacroInfo_Caption"></a> Caption

```csharp
string Caption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Macros_ICamApiMacroInfo_Description"></a> Description

```csharp
string Description { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Macros_ICamApiMacroInfo_ExecutablePath"></a> ExecutablePath

```csharp
string ExecutablePath { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Macros_ICamApiMacroInfo_ExecuteExtensionId"></a> ExecuteExtensionId

```csharp
string ExecuteExtensionId { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Macros_ICamApiMacroInfo_Id"></a> Id

```csharp
string Id { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Macros_ICamApiMacroInfo_LanguageId"></a> LanguageId

```csharp
string LanguageId { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Macros_ICamApiMacroInfo_MacroPath"></a> MacroPath

```csharp
string MacroPath { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Macros_ICamApiMacroInfo_Step_System_Int32_"></a> Step\[int\]

```csharp
ICamApiMacroStepInfo Step[int Index] { get; }
```

#### Property Value

 [ICamApiMacroStepInfo](CAMAPI.Macros.ICamApiMacroStepInfo.md)

### <a id="CAMAPI_Macros_ICamApiMacroInfo_StepCount"></a> StepCount

```csharp
int StepCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Macros_ICamApiMacroInfo_Variable_System_Int32_"></a> Variable\[int\]

```csharp
ICamApiMacroVariable Variable[int Index] { get; }
```

#### Property Value

 [ICamApiMacroVariable](CAMAPI.Macros.ICamApiMacroVariable.md)

### <a id="CAMAPI_Macros_ICamApiMacroInfo_VariableCount"></a> VariableCount

```csharp
int VariableCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

