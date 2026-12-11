# <a id="CAMIPC_ToolAssemblies_ICamIpcComponentLibraryInfo"></a> Interface ICamIpcComponentLibraryInfo

Namespace: [CAMIPC.ToolAssemblies](CAMIPC.ToolAssemblies.md)  
Assembly: CAMIPC.ToolAssemblies.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("B573DB97-7F9C-46D8-8B8D-94441C7D7A7F")]
public interface ICamIpcComponentLibraryInfo
```

## Properties

### <a id="CAMIPC_ToolAssemblies_ICamIpcComponentLibraryInfo_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolAssemblies_ICamIpcComponentLibraryInfo_Path"></a> Path

```csharp
string Path { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMIPC_ToolAssemblies_ICamIpcComponentLibraryInfo_GetEnabled_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetEnabled\(ref TExecuteContext\)

```csharp
bool GetEnabled(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ToolAssemblies_ICamIpcComponentLibraryInfo_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolAssemblies_ICamIpcComponentLibraryInfo_Open_CAMIPC_ExecuteContext_TExecuteContext__"></a> Open\(ref TExecuteContext\)

```csharp
ICamIpcComponentLibrary Open(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcComponentLibrary](CAMIPC.ToolAssemblies.ICamIpcComponentLibrary.md)

### <a id="CAMIPC_ToolAssemblies_ICamIpcComponentLibraryInfo_SetEnabled_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetEnabled\(bool, ref TExecuteContext\)

```csharp
void SetEnabled(bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

