# <a id="CAMIPC_TechOperation_ICamIpcUserParametersList"></a> Interface ICamIpcUserParametersList

Namespace: [CAMIPC.TechOperation](CAMIPC.TechOperation.md)  
Assembly: CAMIPC.TechOperation.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("35602FF0-FA11-4BC2-9B33-EACFF4CB34E4")]
public interface ICamIpcUserParametersList
```

## Methods

### <a id="CAMIPC_TechOperation_ICamIpcUserParametersList_Add_System_String_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> Add\(string, string, string, ref TExecuteContext\)

```csharp
ICamIpcUserParameter Add(string Name, string Value, string Comment, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Comment` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcUserParameter](CAMIPC.TechOperation.ICamIpcUserParameter.md)

### <a id="CAMIPC_TechOperation_ICamIpcUserParametersList_Delete_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> Delete\(string, ref TExecuteContext\)

```csharp
bool Delete(string Name, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcUserParametersList_FindByName_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> FindByName\(string, ref TExecuteContext\)

```csharp
ICamIpcUserParameter FindByName(string Name, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcUserParameter](CAMIPC.TechOperation.ICamIpcUserParameter.md)

### <a id="CAMIPC_TechOperation_ICamIpcUserParametersList_GetCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCount\(ref TExecuteContext\)

```csharp
int GetCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_TechOperation_ICamIpcUserParametersList_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_TechOperation_ICamIpcUserParametersList_GetItem_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetItem\(int, ref TExecuteContext\)

```csharp
ICamIpcUserParameter GetItem(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcUserParameter](CAMIPC.TechOperation.ICamIpcUserParameter.md)

### <a id="CAMIPC_TechOperation_ICamIpcUserParametersList_IndexOf_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> IndexOf\(string, ref TExecuteContext\)

```csharp
int IndexOf(string Name, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

