# <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoMainTab"></a> Interface ICamIpcExtensionTypeInfoMainTab

Namespace: [CAMIPC.ExtensionManager](CAMIPC.ExtensionManager.md)  
Assembly: CAMIPC.ExtensionManager.dll  

```csharp
[Guid("73369E64-A4A6-416C-A051-E9F26E7E350F")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcExtensionTypeInfoMainTab
```

## Methods

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoMainTab_GetCaption_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCaption\(ref TExecuteContext\)

```csharp
string GetCaption(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoMainTab_GetHintText_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetHintText\(ref TExecuteContext\)

```csharp
string GetHintText(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoMainTab_GetIconPath_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIconPath\(ref TExecuteContext\)

```csharp
string GetIconPath(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoMainTab_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoMainTab_GetOrder_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetOrder\(ref TExecuteContext\)

```csharp
int GetOrder(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoMainTab_SetCaption_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetCaption\(string, ref TExecuteContext\)

```csharp
void SetCaption(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoMainTab_SetHintText_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetHintText\(string, ref TExecuteContext\)

```csharp
void SetHintText(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoMainTab_SetIconPath_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetIconPath\(string, ref TExecuteContext\)

```csharp
void SetIconPath(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoMainTab_SetOrder_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetOrder\(int, ref TExecuteContext\)

```csharp
void SetOrder(int Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

