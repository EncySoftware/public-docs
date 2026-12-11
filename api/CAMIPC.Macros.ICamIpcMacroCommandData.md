# <a id="CAMIPC_Macros_ICamIpcMacroCommandData"></a> Interface ICamIpcMacroCommandData

Namespace: [CAMIPC.Macros](CAMIPC.Macros.md)  
Assembly: CAMIPC.Macros.dll  

```csharp
[Guid("457AB49A-B655-4F7E-92E9-A88BCFBDEE4D")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMacroCommandData
```

## Methods

### <a id="CAMIPC_Macros_ICamIpcMacroCommandData_GetBool_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetBool\(string, ref TExecuteContext\)

```csharp
bool GetBool(string key, ref TExecuteContext ExecuteContext)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandData_GetCommandType_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCommandType\(ref TExecuteContext\)

```csharp
int GetCommandType(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandData_GetFloat_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFloat\(string, ref TExecuteContext\)

```csharp
double GetFloat(string key, ref TExecuteContext ExecuteContext)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandData_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandData_GetInt_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInt\(string, ref TExecuteContext\)

```csharp
int GetInt(string key, ref TExecuteContext ExecuteContext)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandData_GetStr_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetStr\(string, ref TExecuteContext\)

```csharp
string GetStr(string key, ref TExecuteContext ExecuteContext)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandData_SetBool_System_String_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetBool\(string, bool, ref TExecuteContext\)

```csharp
void SetBool(string key, bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandData_SetFloat_System_String_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetFloat\(string, double, ref TExecuteContext\)

```csharp
void SetFloat(string key, double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandData_SetInt_System_String_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetInt\(string, int, ref TExecuteContext\)

```csharp
void SetInt(string key, int Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandData_SetStr_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetStr\(string, string, ref TExecuteContext\)

```csharp
void SetStr(string key, string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

