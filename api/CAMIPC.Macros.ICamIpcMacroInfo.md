# <a id="CAMIPC_Macros_ICamIpcMacroInfo"></a> Interface ICamIpcMacroInfo

Namespace: [CAMIPC.Macros](CAMIPC.Macros.md)  
Assembly: CAMIPC.Macros.dll  

```csharp
[Guid("3013B7A6-B2F4-414E-8C6B-EFCFA2E67F96")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMacroInfo
```

## Methods

### <a id="CAMIPC_Macros_ICamIpcMacroInfo_GetCaption_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCaption\(ref TExecuteContext\)

```csharp
string GetCaption(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroInfo_GetDescription_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetDescription\(ref TExecuteContext\)

```csharp
string GetDescription(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroInfo_GetExecutablePath_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetExecutablePath\(ref TExecuteContext\)

```csharp
string GetExecutablePath(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroInfo_GetExecuteExtensionId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetExecuteExtensionId\(ref TExecuteContext\)

```csharp
string GetExecuteExtensionId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroInfo_GetId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetId\(ref TExecuteContext\)

```csharp
string GetId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroInfo_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroInfo_GetLanguageId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetLanguageId\(ref TExecuteContext\)

```csharp
string GetLanguageId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroInfo_GetMacroPath_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMacroPath\(ref TExecuteContext\)

```csharp
string GetMacroPath(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroInfo_GetStep_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetStep\(int, ref TExecuteContext\)

```csharp
ICamIpcMacroStepInfo GetStep(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMacroStepInfo](CAMIPC.Macros.ICamIpcMacroStepInfo.md)

### <a id="CAMIPC_Macros_ICamIpcMacroInfo_GetStepCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetStepCount\(ref TExecuteContext\)

```csharp
int GetStepCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Macros_ICamIpcMacroInfo_SetCaption_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetCaption\(string, ref TExecuteContext\)

```csharp
void SetCaption(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroInfo_SetDescription_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetDescription\(string, ref TExecuteContext\)

```csharp
void SetDescription(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroInfo_SetExecutablePath_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetExecutablePath\(string, ref TExecuteContext\)

```csharp
void SetExecutablePath(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroInfo_SetExecuteExtensionId_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetExecuteExtensionId\(string, ref TExecuteContext\)

```csharp
void SetExecuteExtensionId(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroInfo_SetId_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetId\(string, ref TExecuteContext\)

```csharp
void SetId(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroInfo_SetLanguageId_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetLanguageId\(string, ref TExecuteContext\)

```csharp
void SetLanguageId(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroInfo_SetMacroPath_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetMacroPath\(string, ref TExecuteContext\)

```csharp
void SetMacroPath(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

