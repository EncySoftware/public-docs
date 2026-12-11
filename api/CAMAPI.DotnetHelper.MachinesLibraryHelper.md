# <a id="CAMAPI_DotnetHelper_MachinesLibraryHelper"></a> Class MachinesLibraryHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMachinesLibrary](CAMAPI.MachinesLibrary.ICamApiMachinesLibrary.md)

```csharp
public static class MachinesLibraryHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MachinesLibraryHelper](CAMAPI.DotnetHelper.MachinesLibraryHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MachinesLibraryHelper_AddScanFolder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachinesLibrary_ICamApiMachinesLibrary__System_String_"></a> AddScanFolder\(ComWrapper<ICamApiMachinesLibrary\>, string\)

Add a user folder to scan for machine schemas (scanned immediately, persists across restarts)

```csharp
public static void AddScanFolder(this ComWrapper<ICamApiMachinesLibrary> machinesLibraryCom, string path)
```

#### Parameters

`machinesLibraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachinesLibrary](CAMAPI.MachinesLibrary.ICamApiMachinesLibrary.md)\>

Machines library

`path` [string](https://learn.microsoft.com/dotnet/api/system.string)

Absolute path to the folder

### <a id="CAMAPI_DotnetHelper_MachinesLibraryHelper_CurrentMachine_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachinesLibrary_ICamApiMachinesLibrary__"></a> CurrentMachine\(ComWrapper<ICamApiMachinesLibrary\>\)

Current project machine (read-only)

```csharp
public static ComWrapper<ICamApiMachineInfo> CurrentMachine(this ComWrapper<ICamApiMachinesLibrary> machinesLibraryCom)
```

#### Parameters

`machinesLibraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachinesLibrary](CAMAPI.MachinesLibrary.ICamApiMachinesLibrary.md)\>

Machines library

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineInfo](CAMAPI.Machine.ICamApiMachineInfo.md)\>

### <a id="CAMAPI_DotnetHelper_MachinesLibraryHelper_EnumerateMachines_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachinesLibrary_ICamApiMachinesLibrary__"></a> EnumerateMachines\(ComWrapper<ICamApiMachinesLibrary\>\)

Enumerate all machines currently known to the library (indexed scan folders,
registered files and machines of recently opened projects)

```csharp
public static IEnumerable<ComWrapper<ICamApiMachineInfo>> EnumerateMachines(this ComWrapper<ICamApiMachinesLibrary> machinesLibraryCom)
```

#### Parameters

`machinesLibraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachinesLibrary](CAMAPI.MachinesLibrary.ICamApiMachinesLibrary.md)\>

Machines library

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineInfo](CAMAPI.Machine.ICamApiMachineInfo.md)\>\>

### <a id="CAMAPI_DotnetHelper_MachinesLibraryHelper_FindMachine_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachinesLibrary_ICamApiMachinesLibrary__System_Guid_System_String_System_String_"></a> FindMachine\(ComWrapper<ICamApiMachinesLibrary\>, Guid, string, string\)

Try to find best matching machine by guid, optional filePath and typeName

```csharp
public static ComWrapper<ICamApiMachineInfo> FindMachine(this ComWrapper<ICamApiMachinesLibrary> machinesLibraryCom, Guid guid, string filePath, string typeName)
```

#### Parameters

`machinesLibraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachinesLibrary](CAMAPI.MachinesLibrary.ICamApiMachinesLibrary.md)\>

Machines library

`guid` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

Machine schema GUID

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

Optional path to machine schema file

`typeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

Optional machine type name

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineInfo](CAMAPI.Machine.ICamApiMachineInfo.md)\>

### <a id="CAMAPI_DotnetHelper_MachinesLibraryHelper_LoadMachineFromFile_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachinesLibrary_ICamApiMachinesLibrary__System_String_System_String_"></a> LoadMachineFromFile\(ComWrapper<ICamApiMachinesLibrary\>, string, string\)

Load machine info directly from a schema file, bypassing the machines search tree.
Throws when the file has no matching machine type or cannot be loaded.

```csharp
public static ComWrapper<ICamApiMachineInfo> LoadMachineFromFile(this ComWrapper<ICamApiMachinesLibrary> machinesLibraryCom, string schemaFilePath, string typeName)
```

#### Parameters

`machinesLibraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachinesLibrary](CAMAPI.MachinesLibrary.ICamApiMachinesLibrary.md)\>

Machines library

`schemaFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

Absolute path to the machine schema file

`typeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

Root machine type; "" picks the first machine type in the file

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineInfo](CAMAPI.Machine.ICamApiMachineInfo.md)\>

### <a id="CAMAPI_DotnetHelper_MachinesLibraryHelper_RegisterCurrentMachineChangedHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachinesLibrary_ICamApiMachinesLibrary__System_String_System_Action_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineInfo___System_Boolean_"></a> RegisterCurrentMachineChangedHandler\(ComWrapper<ICamApiMachinesLibrary\>, string, Action<ComWrapper<ICamApiMachineInfo\>\>, bool\)

Subscribe to the machine change of the active project. By default the callback fires
asynchronously on a background thread (marshal to the UI thread before touching UI).
Pass async=false to receive it on the thread that changed the machine. The wrapper
handed to the callback is disposed right after it returns, and it is null-wrapped
when the project is left without a machine

```csharp
public static object RegisterCurrentMachineChangedHandler(this ComWrapper<ICamApiMachinesLibrary> machinesLibraryCom, string handlerIdent, Action<ComWrapper<ICamApiMachineInfo>> onChanged, bool async = true)
```

#### Parameters

`machinesLibraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachinesLibrary](CAMAPI.MachinesLibrary.ICamApiMachinesLibrary.md)\>

Machines library

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

Identifier to unsubscribe with

`onChanged` [Action](https://learn.microsoft.com/dotnet/api/system.action\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineInfo](CAMAPI.Machine.ICamApiMachineInfo.md)\>\>

Callback receiving the new machine

`async` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Whether the callback runs on a background thread

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

Handler object - keep the reference alive while subscribed

### <a id="CAMAPI_DotnetHelper_MachinesLibraryHelper_RemoveScanFolder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachinesLibrary_ICamApiMachinesLibrary__System_String_"></a> RemoveScanFolder\(ComWrapper<ICamApiMachinesLibrary\>, string\)

Remove a previously added user scan folder

```csharp
public static void RemoveScanFolder(this ComWrapper<ICamApiMachinesLibrary> machinesLibraryCom, string path)
```

#### Parameters

`machinesLibraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachinesLibrary](CAMAPI.MachinesLibrary.ICamApiMachinesLibrary.md)\>

Machines library

`path` [string](https://learn.microsoft.com/dotnet/api/system.string)

Absolute path to the folder

### <a id="CAMAPI_DotnetHelper_MachinesLibraryHelper_Rescan_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachinesLibrary_ICamApiMachinesLibrary__"></a> Rescan\(ComWrapper<ICamApiMachinesLibrary\>\)

Re-index all scan folders from the file system without restarting CAM

```csharp
public static void Rescan(this ComWrapper<ICamApiMachinesLibrary> machinesLibraryCom)
```

#### Parameters

`machinesLibraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachinesLibrary](CAMAPI.MachinesLibrary.ICamApiMachinesLibrary.md)\>

Machines library

### <a id="CAMAPI_DotnetHelper_MachinesLibraryHelper_ScanFolders_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachinesLibrary_ICamApiMachinesLibrary__"></a> ScanFolders\(ComWrapper<ICamApiMachinesLibrary\>\)

Folders currently scanned for machine schemas. Not every machine of the library
comes from them - see [EnumerateMachines(ComWrapper\<ICamApiMachinesLibrary\>)](CAMAPI.DotnetHelper.MachinesLibraryHelper.md#CAMAPI_DotnetHelper_MachinesLibraryHelper_EnumerateMachines_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachinesLibrary_ICamApiMachinesLibrary__)

```csharp
public static ComWrapper<IListString> ScanFolders(this ComWrapper<ICamApiMachinesLibrary> machinesLibraryCom)
```

#### Parameters

`machinesLibraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachinesLibrary](CAMAPI.MachinesLibrary.ICamApiMachinesLibrary.md)\>

Machines library

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListString](CAMAPI.Generic.List.IListString.md)\>

### <a id="CAMAPI_DotnetHelper_MachinesLibraryHelper_TryLoadMachineFromFile_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachinesLibrary_ICamApiMachinesLibrary__System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TryLoadMachineFromFile\(ComWrapper<ICamApiMachinesLibrary\>, string, string, out TResultStatus\)

Load machine info directly from a schema file, bypassing the machines search tree.
Returns the status instead of throwing.

```csharp
public static ComWrapper<ICamApiMachineInfo> TryLoadMachineFromFile(this ComWrapper<ICamApiMachinesLibrary> machinesLibraryCom, string schemaFilePath, string typeName, out TResultStatus status)
```

#### Parameters

`machinesLibraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachinesLibrary](CAMAPI.MachinesLibrary.ICamApiMachinesLibrary.md)\>

Machines library

`schemaFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

Absolute path to the machine schema file

`typeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

Root machine type; "" picks the first machine type in the file

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

Result status of the operation

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineInfo](CAMAPI.Machine.ICamApiMachineInfo.md)\>

### <a id="CAMAPI_DotnetHelper_MachinesLibraryHelper_UnregisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachinesLibrary_ICamApiMachinesLibrary__System_String_"></a> UnregisterHandler\(ComWrapper<ICamApiMachinesLibrary\>, string\)

Unsubscribe a previously registered handler of machines library events

```csharp
public static void UnregisterHandler(this ComWrapper<ICamApiMachinesLibrary> machinesLibraryCom, string handlerIdent)
```

#### Parameters

`machinesLibraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachinesLibrary](CAMAPI.MachinesLibrary.ICamApiMachinesLibrary.md)\>

Machines library

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

Identifier used on subscribing

