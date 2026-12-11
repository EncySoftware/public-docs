# <a id="CAMIPC_TechOperation_ICamIpcUserParameter"></a> Interface ICamIpcUserParameter

Namespace: [CAMIPC.TechOperation](CAMIPC.TechOperation.md)  
Assembly: CAMIPC.TechOperation.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("3AEF94DE-4012-4AFE-ADC8-265802082016")]
public interface ICamIpcUserParameter
```

## Methods

### <a id="CAMIPC_TechOperation_ICamIpcUserParameter_GetComment_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetComment\(ref TExecuteContext\)

```csharp
string GetComment(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_TechOperation_ICamIpcUserParameter_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_TechOperation_ICamIpcUserParameter_GetName_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetName\(ref TExecuteContext\)

```csharp
string GetName(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_TechOperation_ICamIpcUserParameter_GetValue_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetValue\(ref TExecuteContext\)

```csharp
string GetValue(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_TechOperation_ICamIpcUserParameter_SetComment_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetComment\(string, ref TExecuteContext\)

```csharp
void SetComment(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_TechOperation_ICamIpcUserParameter_SetValue_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetValue\(string, ref TExecuteContext\)

```csharp
void SetValue(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

