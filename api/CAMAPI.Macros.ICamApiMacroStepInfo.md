# <a id="CAMAPI_Macros_ICamApiMacroStepInfo"></a> Interface ICamApiMacroStepInfo

Namespace: [CAMAPI.Macros](CAMAPI.Macros.md)  
Assembly: CAMAPI.Macros.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("E1F2A3B4-C5D6-4E78-9012-ABCDEF345678")]
public interface ICamApiMacroStepInfo
```

## Properties

### <a id="CAMAPI_Macros_ICamApiMacroStepInfo_CommandType"></a> CommandType

```csharp
TMacroCommandType CommandType { get; }
```

#### Property Value

 [TMacroCommandType](CAMAPI.Macros.TMacroCommandType.md)

### <a id="CAMAPI_Macros_ICamApiMacroStepInfo_DisplayText"></a> DisplayText

```csharp
string DisplayText { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Macros_ICamApiMacroStepInfo_GroupCaption"></a> GroupCaption

```csharp
string GroupCaption { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Macros_ICamApiMacroStepInfo_IsComposite"></a> IsComposite

```csharp
bool IsComposite { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Macros_ICamApiMacroStepInfo_IsModelItem"></a> IsModelItem

```csharp
bool IsModelItem { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Macros_ICamApiMacroStepInfo_IsUseCurrent"></a> IsUseCurrent

```csharp
bool IsUseCurrent { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Macros_ICamApiMacroStepInfo_OpType"></a> OpType

```csharp
string OpType { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Macros_ICamApiMacroStepInfo_Param_System_Int32_"></a> Param\[int\]

```csharp
ICamApiMacroStepParam Param[int Index] { get; }
```

#### Property Value

 [ICamApiMacroStepParam](CAMAPI.Macros.ICamApiMacroStepParam.md)

### <a id="CAMAPI_Macros_ICamApiMacroStepInfo_ParamCount"></a> ParamCount

```csharp
int ParamCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Macros_ICamApiMacroStepInfo_PropPath"></a> PropPath

```csharp
string PropPath { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Macros_ICamApiMacroStepInfo_SupportsUseCurrent"></a> SupportsUseCurrent

```csharp
bool SupportsUseCurrent { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

