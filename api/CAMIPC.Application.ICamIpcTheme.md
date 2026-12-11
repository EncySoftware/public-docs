# <a id="CAMIPC_Application_ICamIpcTheme"></a> Interface ICamIpcTheme

Namespace: [CAMIPC.Application](CAMIPC.Application.md)  
Assembly: CAMIPC.Application.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("8A7C4F31-2E5D-4B91-9C64-1F3A8E92D7B6")]
public interface ICamIpcTheme
```

## Methods

### <a id="CAMIPC_Application_ICamIpcTheme_GetColor_CAMAPI_Application_TCamApiColorKind_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetColor\(TCamApiColorKind, ref TExecuteContext\)

```csharp
int GetColor(TCamApiColorKind ColorKind, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ColorKind` [TCamApiColorKind](CAMAPI.Application.TCamApiColorKind.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Application_ICamIpcTheme_GetIndex_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIndex\(ref TExecuteContext\)

```csharp
int GetIndex(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Application_ICamIpcTheme_GetIsDark_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsDark\(ref TExecuteContext\)

```csharp
bool GetIsDark(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Application_ICamIpcTheme_GetKind_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetKind\(ref TExecuteContext\)

```csharp
TCamApiThemeKind GetKind(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TCamApiThemeKind](CAMAPI.Application.TCamApiThemeKind.md)

### <a id="CAMIPC_Application_ICamIpcTheme_GetName_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetName\(ref TExecuteContext\)

```csharp
string GetName(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

