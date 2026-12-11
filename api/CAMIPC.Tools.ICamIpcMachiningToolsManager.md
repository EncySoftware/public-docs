# <a id="CAMIPC_Tools_ICamIpcMachiningToolsManager"></a> Interface ICamIpcMachiningToolsManager

Namespace: [CAMIPC.Tools](CAMIPC.Tools.md)  
Assembly: CAMIPC.Tools.dll  

```csharp
[Guid("3BBF4605-5649-4A2B-8266-2781F054FEC6")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMachiningToolsManager
```

## Methods

### <a id="CAMIPC_Tools_ICamIpcMachiningToolsManager_AddToolToProject_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddToolToProject\(string, string, ref TExecuteContext\)

```csharp
void AddToolToProject(string LibraryPath, string ToolID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ToolID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Tools_ICamIpcMachiningToolsManager_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Tools_ICamIpcMachiningToolsManager_OpenExistingLibrary_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> OpenExistingLibrary\(string, ref TExecuteContext\)

```csharp
void OpenExistingLibrary(string LibraryPath, ref TExecuteContext ExecuteContext)
```

#### Parameters

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

