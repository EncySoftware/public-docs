# <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoModelFormerItems"></a> Interface ICamIpcExtensionTypeInfoModelFormerItems

Namespace: [CAMIPC.ExtensionManager](CAMIPC.ExtensionManager.md)  
Assembly: CAMIPC.ExtensionManager.dll  

```csharp
[Guid("8CD2395A-B1FA-41E0-A35E-65FD34BCC589")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcExtensionTypeInfoModelFormerItems
```

## Methods

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoModelFormerItems_GetFilterType_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFilterType\(ref TExecuteContext\)

```csharp
string GetFilterType(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoModelFormerItems_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoModelFormerItems_GetModelFormerTypes_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetModelFormerTypes\(ref TExecuteContext\)

```csharp
IListString GetModelFormerTypes(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoModelFormerItems_GetOperationTypes_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetOperationTypes\(ref TExecuteContext\)

```csharp
IListString GetOperationTypes(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoModelFormerItems_SetFilterType_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetFilterType\(string, ref TExecuteContext\)

```csharp
void SetFilterType(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoModelFormerItems_SetModelFormerTypes_CAMAPI_Generic_List_IListString_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetModelFormerTypes\(IListString, ref TExecuteContext\)

```csharp
void SetModelFormerTypes(IListString Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [IListString](CAMAPI.Generic.List.IListString.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoModelFormerItems_SetOperationTypes_CAMAPI_Generic_List_IListString_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetOperationTypes\(IListString, ref TExecuteContext\)

```csharp
void SetOperationTypes(IListString Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [IListString](CAMAPI.Generic.List.IListString.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

