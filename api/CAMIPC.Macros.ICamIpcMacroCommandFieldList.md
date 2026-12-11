# <a id="CAMIPC_Macros_ICamIpcMacroCommandFieldList"></a> Interface ICamIpcMacroCommandFieldList

Namespace: [CAMIPC.Macros](CAMIPC.Macros.md)  
Assembly: CAMIPC.Macros.dll  

```csharp
[Guid("7D2E8B14-3A6F-4D51-9C0E-2B8F1A4D6E3C")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMacroCommandFieldList
```

## Methods

### <a id="CAMIPC_Macros_ICamIpcMacroCommandFieldList_GetCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCount\(ref TExecuteContext\)

```csharp
int GetCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandFieldList_GetFieldType_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFieldType\(int, ref TExecuteContext\)

```csharp
int GetFieldType(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandFieldList_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandFieldList_GetKey_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetKey\(int, ref TExecuteContext\)

```csharp
string GetKey(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandFieldList_GetRequired_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetRequired\(int, ref TExecuteContext\)

```csharp
bool GetRequired(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

