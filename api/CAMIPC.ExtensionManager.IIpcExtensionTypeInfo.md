# <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeInfo"></a> Interface IIpcExtensionTypeInfo

Namespace: [CAMIPC.ExtensionManager](CAMIPC.ExtensionManager.md)  
Assembly: CAMIPC.ExtensionManager.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("7A4E5719-E549-4765-8531-D56DE49426D8")]
public interface IIpcExtensionTypeInfo
```

## Methods

### <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeInfo_Copy_CAMIPC_ExtensionManager_IIpcExtensionTypeInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> Copy\(IIpcExtensionTypeInfo, ref TExecuteContext\)

```csharp
void Copy(IIpcExtensionTypeInfo source, ref TExecuteContext ExecuteContext)
```

#### Parameters

`source` [IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeInfo_EmptyValues_CAMIPC_ExecuteContext_TExecuteContext__"></a> EmptyValues\(ref TExecuteContext\)

```csharp
void EmptyValues(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeInfo_GetGroup_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetGroup\(ref TExecuteContext\)

```csharp
string GetGroup(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeInfo_GetId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetId\(ref TExecuteContext\)

```csharp
string GetId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeInfo_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeInfo_GetMaxApiVersion_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMaxApiVersion\(ref TExecuteContext\)

```csharp
string GetMaxApiVersion(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeInfo_GetMinApiVersion_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMinApiVersion\(ref TExecuteContext\)

```csharp
string GetMinApiVersion(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeInfo_GetName_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetName\(ref TExecuteContext\)

```csharp
string GetName(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeInfo_GetVersion_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetVersion\(ref TExecuteContext\)

```csharp
string GetVersion(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeInfo_SetGroup_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetGroup\(string, ref TExecuteContext\)

```csharp
void SetGroup(string Group, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Group` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeInfo_SetId_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetId\(string, ref TExecuteContext\)

```csharp
void SetId(string Id, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeInfo_SetMaxApiVersion_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetMaxApiVersion\(string, ref TExecuteContext\)

```csharp
void SetMaxApiVersion(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeInfo_SetMinApiVersion_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetMinApiVersion\(string, ref TExecuteContext\)

```csharp
void SetMinApiVersion(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeInfo_SetName_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetName\(string, ref TExecuteContext\)

```csharp
void SetName(string Name, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeInfo_SetVersion_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetVersion\(string, ref TExecuteContext\)

```csharp
void SetVersion(string Version, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Version` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeInfo_Update_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> Update\(string, ref TExecuteContext\)

```csharp
void Update(string source, ref TExecuteContext ExecuteContext)
```

#### Parameters

`source` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

