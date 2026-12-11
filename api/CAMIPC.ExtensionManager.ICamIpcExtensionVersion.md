# <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersion"></a> Interface ICamIpcExtensionVersion

Namespace: [CAMIPC.ExtensionManager](CAMIPC.ExtensionManager.md)  
Assembly: CAMIPC.ExtensionManager.dll  

```csharp
[Guid("06E8C669-BB9B-4E0F-8A8D-EDE5F9D0BA62")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcExtensionVersion
```

## Methods

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersion_GetCompatible_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCompatible\(ref TExecuteContext\)

```csharp
bool GetCompatible(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersion_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersion_GetMinCamVersion_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMinCamVersion\(ref TExecuteContext\)

```csharp
string GetMinCamVersion(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersion_GetPrerelease_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPrerelease\(ref TExecuteContext\)

```csharp
bool GetPrerelease(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersion_GetPublishedAt_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPublishedAt\(ref TExecuteContext\)

```csharp
double GetPublishedAt(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersion_GetReleaseNotes_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetReleaseNotes\(ref TExecuteContext\)

```csharp
string GetReleaseNotes(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersion_GetRequiresRestart_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetRequiresRestart\(ref TExecuteContext\)

```csharp
bool GetRequiresRestart(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersion_GetVersion_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetVersion\(ref TExecuteContext\)

```csharp
string GetVersion(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersion_GetWithdrawn_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetWithdrawn\(ref TExecuteContext\)

```csharp
bool GetWithdrawn(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersion_SetCompatible_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetCompatible\(bool, ref TExecuteContext\)

```csharp
void SetCompatible(bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersion_SetMinCamVersion_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetMinCamVersion\(string, ref TExecuteContext\)

```csharp
void SetMinCamVersion(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersion_SetPrerelease_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetPrerelease\(bool, ref TExecuteContext\)

```csharp
void SetPrerelease(bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersion_SetPublishedAt_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetPublishedAt\(double, ref TExecuteContext\)

```csharp
void SetPublishedAt(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersion_SetReleaseNotes_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetReleaseNotes\(string, ref TExecuteContext\)

```csharp
void SetReleaseNotes(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersion_SetRequiresRestart_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetRequiresRestart\(bool, ref TExecuteContext\)

```csharp
void SetRequiresRestart(bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersion_SetVersion_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetVersion\(string, ref TExecuteContext\)

```csharp
void SetVersion(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionVersion_SetWithdrawn_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetWithdrawn\(bool, ref TExecuteContext\)

```csharp
void SetWithdrawn(bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

