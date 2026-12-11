# <a id="CAMIPC_FunctionalTest_IIpcFunctionalTest"></a> Interface IIpcFunctionalTest

Namespace: [CAMIPC.FunctionalTest](CAMIPC.FunctionalTest.md)  
Assembly: CAMIPC.FunctionalTest.dll  

```csharp
[Guid("F2BB1791-5B4C-4B3F-85C3-F5D6D4C6012C")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IIpcFunctionalTest
```

## Methods

### <a id="CAMIPC_FunctionalTest_IIpcFunctionalTest_CheckActiveProjectHasNoIncorrectChars_CAMIPC_ExecuteContext_TExecuteContext__"></a> CheckActiveProjectHasNoIncorrectChars\(ref TExecuteContext\)

```csharp
void CheckActiveProjectHasNoIncorrectChars(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_FunctionalTest_IIpcFunctionalTest_CompareEtalon_System_String_CAMAPI_Generic_List_IListString_CAMIPC_ExecuteContext_TExecuteContext__"></a> CompareEtalon\(string, IListString, ref TExecuteContext\)

```csharp
void CompareEtalon(string EtalonPath, IListString IgnoreItems, ref TExecuteContext ExecuteContext)
```

#### Parameters

`EtalonPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`IgnoreItems` [IListString](CAMAPI.Generic.List.IListString.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_FunctionalTest_IIpcFunctionalTest_CompareEtalonSources_System_String_CAMAPI_Generic_List_IListString_CAMIPC_ExecuteContext_TExecuteContext__"></a> CompareEtalonSources\(string, IListString, ref TExecuteContext\)

```csharp
void CompareEtalonSources(string EtalonPath, IListString IgnoreItems, ref TExecuteContext ExecuteContext)
```

#### Parameters

`EtalonPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`IgnoreItems` [IListString](CAMAPI.Generic.List.IListString.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_FunctionalTest_IIpcFunctionalTest_Import_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> Import\(string, ref TExecuteContext\)

```csharp
void Import(string ImportFilePath, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ImportFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_FunctionalTest_IIpcFunctionalTest_MakeEtalon_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> MakeEtalon\(string, ref TExecuteContext\)

```csharp
void MakeEtalon(string EtalonPath, ref TExecuteContext ExecuteContext)
```

#### Parameters

`EtalonPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_FunctionalTest_IIpcFunctionalTest_NewProject_CAMIPC_ExecuteContext_TExecuteContext__"></a> NewProject\(ref TExecuteContext\)

```csharp
void NewProject(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_FunctionalTest_IIpcFunctionalTest_ResetSimulation_CAMIPC_ExecuteContext_TExecuteContext__"></a> ResetSimulation\(ref TExecuteContext\)

```csharp
void ResetSimulation(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_FunctionalTest_IIpcFunctionalTest_Run_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> Run\(string, ref TExecuteContext\)

```csharp
void Run(string TestPath, ref TExecuteContext ExecuteContext)
```

#### Parameters

`TestPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_FunctionalTest_IIpcFunctionalTest_RunScript_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> RunScript\(string, ref TExecuteContext\)

```csharp
void RunScript(string ScriptPath, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ScriptPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_FunctionalTest_IIpcFunctionalTest_SaveStcx_CAMIPC_ExecuteContext_TExecuteContext__"></a> SaveStcx\(ref TExecuteContext\)

```csharp
void SaveStcx(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_FunctionalTest_IIpcFunctionalTest_SetMultiprocessorMode_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetMultiprocessorMode\(bool, ref TExecuteContext\)

```csharp
void SetMultiprocessorMode(bool MultiprocessorMode, ref TExecuteContext ExecuteContext)
```

#### Parameters

`MultiprocessorMode` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_FunctionalTest_IIpcFunctionalTest_SetSimulationByGCode_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetSimulationByGCode\(bool, ref TExecuteContext\)

```csharp
void SetSimulationByGCode(bool SimulationByGCode, ref TExecuteContext ExecuteContext)
```

#### Parameters

`SimulationByGCode` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_FunctionalTest_IIpcFunctionalTest_SimulateAll_CAMIPC_ExecuteContext_TExecuteContext__"></a> SimulateAll\(ref TExecuteContext\)

```csharp
void SimulateAll(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_FunctionalTest_IIpcFunctionalTest_SimulateAllSmooth_CAMIPC_ExecuteContext_TExecuteContext__"></a> SimulateAllSmooth\(ref TExecuteContext\)

```csharp
void SimulateAllSmooth(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

