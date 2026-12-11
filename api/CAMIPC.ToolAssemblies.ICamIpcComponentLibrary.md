# <a id="CAMIPC_ToolAssemblies_ICamIpcComponentLibrary"></a> Interface ICamIpcComponentLibrary

Namespace: [CAMIPC.ToolAssemblies](CAMIPC.ToolAssemblies.md)  
Assembly: CAMIPC.ToolAssemblies.dll  

```csharp
[Guid("38ABF0DE-C684-4E7F-A095-ADAA9C6F6755")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcComponentLibrary
```

## Properties

### <a id="CAMIPC_ToolAssemblies_ICamIpcComponentLibrary_IsReadOnly"></a> IsReadOnly

```csharp
bool IsReadOnly { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ToolAssemblies_ICamIpcComponentLibrary_Kind"></a> Kind

```csharp
TCamApiComponentLibraryKind Kind { get; }
```

#### Property Value

 [TCamApiComponentLibraryKind](CAMAPI.ToolAssemblies.TCamApiComponentLibraryKind.md)

### <a id="CAMIPC_ToolAssemblies_ICamIpcComponentLibrary_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolAssemblies_ICamIpcComponentLibrary_Path"></a> Path

```csharp
string Path { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMIPC_ToolAssemblies_ICamIpcComponentLibrary_GetComponent_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetComponent\(int, ref TExecuteContext\)

```csharp
ICamIpcToolComponent GetComponent(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcToolComponent](CAMIPC.ToolAssemblies.ICamIpcToolComponent.md)

### <a id="CAMIPC_ToolAssemblies_ICamIpcComponentLibrary_GetComponentsCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetComponentsCount\(ref TExecuteContext\)

```csharp
int GetComponentsCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ToolAssemblies_ICamIpcComponentLibrary_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolAssemblies_ICamIpcComponentLibrary_ImportGTC_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> ImportGTC\(string, ref TExecuteContext\)

```csharp
ICamIpcToolComponentList ImportGTC(string FileName, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcToolComponentList](CAMIPC.ToolAssemblies.ICamIpcToolComponentList.md)

