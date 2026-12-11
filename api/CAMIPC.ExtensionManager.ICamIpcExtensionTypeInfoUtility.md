# <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtility"></a> Interface ICamIpcExtensionTypeInfoUtility

Namespace: [CAMIPC.ExtensionManager](CAMIPC.ExtensionManager.md)  
Assembly: CAMIPC.ExtensionManager.dll  

```csharp
[Guid("C0D4C99C-F658-449D-A681-BCF47ECCB1C8")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcExtensionTypeInfoUtility
```

## Methods

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtility_GetAutoRun_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAutoRun\(ref TExecuteContext\)

```csharp
bool GetAutoRun(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtility_GetCaption_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCaption\(ref TExecuteContext\)

```csharp
string GetCaption(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtility_GetHintText_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetHintText\(ref TExecuteContext\)

```csharp
string GetHintText(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtility_GetIconPath_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIconPath\(ref TExecuteContext\)

```csharp
string GetIconPath(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtility_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtility_GetLoaderExtensionIdent_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetLoaderExtensionIdent\(ref TExecuteContext\)

```csharp
string GetLoaderExtensionIdent(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtility_SetAutoRun_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetAutoRun\(bool, ref TExecuteContext\)

```csharp
void SetAutoRun(bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtility_SetCaption_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetCaption\(string, ref TExecuteContext\)

```csharp
void SetCaption(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtility_SetHintText_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetHintText\(string, ref TExecuteContext\)

```csharp
void SetHintText(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtility_SetIconPath_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetIconPath\(string, ref TExecuteContext\)

```csharp
void SetIconPath(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtility_SetLoaderExtensionIdent_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetLoaderExtensionIdent\(string, ref TExecuteContext\)

```csharp
void SetLoaderExtensionIdent(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

