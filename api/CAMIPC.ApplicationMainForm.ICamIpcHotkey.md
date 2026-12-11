# <a id="CAMIPC_ApplicationMainForm_ICamIpcHotkey"></a> Interface ICamIpcHotkey

Namespace: [CAMIPC.ApplicationMainForm](CAMIPC.ApplicationMainForm.md)  
Assembly: CAMIPC.ApplicationMainForm.dll  

```csharp
[Guid("4B81F3A0-6C29-4D57-9E14-8A72D0B5E6C3")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcHotkey
```

## Methods

### <a id="CAMIPC_ApplicationMainForm_ICamIpcHotkey_GetCaption_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCaption\(ref TExecuteContext\)

```csharp
string GetCaption(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcHotkey_GetEnabled_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetEnabled\(ref TExecuteContext\)

```csharp
bool GetEnabled(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcHotkey_GetIsReserved_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsReserved\(ref TExecuteContext\)

```csharp
bool GetIsReserved(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcHotkey_GetShortcut_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetShortcut\(ref TExecuteContext\)

```csharp
string GetShortcut(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcHotkey_SetCaption_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetCaption\(string, ref TExecuteContext\)

```csharp
void SetCaption(string Caption, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcHotkey_SetEnabled_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetEnabled\(bool, ref TExecuteContext\)

```csharp
void SetEnabled(bool Enabled, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

