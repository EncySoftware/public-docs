# <a id="CAMIPC_ToolAssemblies_ICamIpcComponentsFramework"></a> Interface ICamIpcComponentsFramework

Namespace: [CAMIPC.ToolAssemblies](CAMIPC.ToolAssemblies.md)  
Assembly: CAMIPC.ToolAssemblies.dll  

```csharp
[Guid("90B4E0BE-A12E-4B34-BCD4-E5C199AD550D")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcComponentsFramework
```

## Properties

### <a id="CAMIPC_ToolAssemblies_ICamIpcComponentsFramework_LibraryManager"></a> LibraryManager

```csharp
ICamIpcComponentLibraryManager LibraryManager { get; }
```

#### Property Value

 [ICamIpcComponentLibraryManager](CAMIPC.ToolAssemblies.ICamIpcComponentLibraryManager.md)

## Methods

### <a id="CAMIPC_ToolAssemblies_ICamIpcComponentsFramework_CreateLibrary_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateLibrary\(string, ref TExecuteContext\)

```csharp
ICamIpcComponentLibrary CreateLibrary(string Path, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Path` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcComponentLibrary](CAMIPC.ToolAssemblies.ICamIpcComponentLibrary.md)

### <a id="CAMIPC_ToolAssemblies_ICamIpcComponentsFramework_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

