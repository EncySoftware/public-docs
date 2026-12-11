# <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtilityRunner"></a> Interface ICamIpcExtensionTypeInfoUtilityRunner

Namespace: [CAMIPC.ExtensionManager](CAMIPC.ExtensionManager.md)  
Assembly: CAMIPC.ExtensionManager.dll  

```csharp
[Guid("F2972F73-2788-4DC0-9764-8845F0368F3F")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcExtensionTypeInfoUtilityRunner
```

## Methods

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtilityRunner_GetFilterTypes_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFilterTypes\(ref TExecuteContext\)

```csharp
string GetFilterTypes(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtilityRunner_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtilityRunner_GetVisibleInEditor_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetVisibleInEditor\(ref TExecuteContext\)

```csharp
bool GetVisibleInEditor(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtilityRunner_SetFilterTypes_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetFilterTypes\(string, ref TExecuteContext\)

```csharp
void SetFilterTypes(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtilityRunner_SetVisibleInEditor_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetVisibleInEditor\(bool, ref TExecuteContext\)

```csharp
void SetVisibleInEditor(bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

