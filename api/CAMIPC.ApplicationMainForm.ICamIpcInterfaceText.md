# <a id="CAMIPC_ApplicationMainForm_ICamIpcInterfaceText"></a> Interface ICamIpcInterfaceText

Namespace: [CAMIPC.ApplicationMainForm](CAMIPC.ApplicationMainForm.md)  
Assembly: CAMIPC.ApplicationMainForm.dll  

```csharp
[Guid("5B761286-EDBB-4284-AF05-C434296E44FD")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcInterfaceText
```

## Methods

### <a id="CAMIPC_ApplicationMainForm_ICamIpcInterfaceText_GetKeys_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetKeys\(ref TExecuteContext\)

```csharp
IListString GetKeys(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcInterfaceText_GetText_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetText\(ref TExecuteContext\)

```csharp
string GetText(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcInterfaceText_SetText_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetText\(string, string, ref TExecuteContext\)

```csharp
void SetText(string Key, string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

