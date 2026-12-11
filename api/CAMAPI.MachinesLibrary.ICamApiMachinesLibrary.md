# <a id="CAMAPI_MachinesLibrary_ICamApiMachinesLibrary"></a> Interface ICamApiMachinesLibrary

Namespace: [CAMAPI.MachinesLibrary](CAMAPI.MachinesLibrary.md)  
Assembly: CAMAPI.MachinesLibrary.dll  

```csharp
[Guid("43B54D38-0B3C-46D4-9129-8F3301A9DB59")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiMachinesLibrary
```

## Properties

### <a id="CAMAPI_MachinesLibrary_ICamApiMachinesLibrary_CurrentMachine"></a> CurrentMachine

```csharp
ICamApiMachineInfo CurrentMachine { get; }
```

#### Property Value

 [ICamApiMachineInfo](CAMAPI.Machine.ICamApiMachineInfo.md)

## Methods

### <a id="CAMAPI_MachinesLibrary_ICamApiMachinesLibrary_AddScanFolder_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> AddScanFolder\(string, out TResultStatus\)

```csharp
void AddScanFolder(string path, out TResultStatus status)
```

#### Parameters

`path` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachinesLibrary_ICamApiMachinesLibrary_FindMachine_System_Guid_System_String_System_String_"></a> FindMachine\(Guid, string, string\)

```csharp
ICamApiMachineInfo FindMachine(Guid guid, string filePath, string typeName)
```

#### Parameters

`guid` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`typeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiMachineInfo](CAMAPI.Machine.ICamApiMachineInfo.md)

### <a id="CAMAPI_MachinesLibrary_ICamApiMachinesLibrary_GetMachines_CAMAPI_ResultStatus_TResultStatus__"></a> GetMachines\(out TResultStatus\)

```csharp
ICamApiMachineInfoIterator GetMachines(out TResultStatus status)
```

#### Parameters

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiMachineInfoIterator](CAMAPI.MachinesLibrary.ICamApiMachineInfoIterator.md)

### <a id="CAMAPI_MachinesLibrary_ICamApiMachinesLibrary_GetScanFolders_CAMAPI_ResultStatus_TResultStatus__"></a> GetScanFolders\(out TResultStatus\)

```csharp
IListString GetScanFolders(out TResultStatus status)
```

#### Parameters

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_MachinesLibrary_ICamApiMachinesLibrary_LoadMachineFromFile_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> LoadMachineFromFile\(string, string, out TResultStatus\)

```csharp
ICamApiMachineInfo LoadMachineFromFile(string schemaFilePath, string typeName, out TResultStatus status)
```

#### Parameters

`schemaFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`typeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiMachineInfo](CAMAPI.Machine.ICamApiMachineInfo.md)

### <a id="CAMAPI_MachinesLibrary_ICamApiMachinesLibrary_RegisterHandler_System_String_CAMAPI_EventHandler_ICamApiEventHandler_CAMAPI_Generic_List_IListString_CAMAPI_ResultStatus_TResultStatus__"></a> RegisterHandler\(string, ICamApiEventHandler, IListString, out TResultStatus\)

```csharp
void RegisterHandler(string HandlerIdent, ICamApiEventHandler Handler, IListString Events, out TResultStatus status)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Handler` [ICamApiEventHandler](CAMAPI.EventHandler.ICamApiEventHandler.md)

`Events` [IListString](CAMAPI.Generic.List.IListString.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachinesLibrary_ICamApiMachinesLibrary_RemoveScanFolder_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> RemoveScanFolder\(string, out TResultStatus\)

```csharp
void RemoveScanFolder(string path, out TResultStatus status)
```

#### Parameters

`path` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachinesLibrary_ICamApiMachinesLibrary_Rescan_CAMAPI_ResultStatus_TResultStatus__"></a> Rescan\(out TResultStatus\)

```csharp
void Rescan(out TResultStatus status)
```

#### Parameters

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachinesLibrary_ICamApiMachinesLibrary_UnregisterHandler_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> UnregisterHandler\(string, out TResultStatus\)

```csharp
void UnregisterHandler(string HandlerIdent, out TResultStatus status)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

