# <a id="CAMIPC_DotnetHelper_MachinesLibraryHelper"></a> Class MachinesLibraryHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcMachinesLibrary](CAMIPC.MachinesLibrary.ICamIpcMachinesLibrary.md)

```csharp
public static class MachinesLibraryHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MachinesLibraryHelper](CAMIPC.DotnetHelper.MachinesLibraryHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_MachinesLibraryHelper_AddScanFolder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachinesLibrary_ICamIpcMachinesLibrary__System_String_"></a> AddScanFolder\(ComWrapper<ICamIpcMachinesLibrary\>, string\)

Add a user folder to scan for machine schemas (scanned immediately, persists across restarts)

```csharp
public static void AddScanFolder(this ComWrapper<ICamIpcMachinesLibrary> libCom, string path)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachinesLibrary](CAMIPC.MachinesLibrary.ICamIpcMachinesLibrary.md)\>

`path` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachinesLibraryHelper_CurrentMachine_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachinesLibrary_ICamIpcMachinesLibrary__"></a> CurrentMachine\(ComWrapper<ICamIpcMachinesLibrary\>\)

Current project machine (read-only)

```csharp
public static ComWrapper<ICamIpcMachineInfo> CurrentMachine(this ComWrapper<ICamIpcMachinesLibrary> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachinesLibrary](CAMIPC.MachinesLibrary.ICamIpcMachinesLibrary.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineInfo](CAMIPC.Machine.ICamIpcMachineInfo.md)\>

### <a id="CAMIPC_DotnetHelper_MachinesLibraryHelper_EnumerateMachines_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachinesLibrary_ICamIpcMachinesLibrary__"></a> EnumerateMachines\(ComWrapper<ICamIpcMachinesLibrary\>\)

Enumerate all machines currently known to the library (indexed scan folders,
registered files and machines of recently opened projects)

```csharp
public static IEnumerable<ComWrapper<ICamIpcMachineInfo>> EnumerateMachines(this ComWrapper<ICamIpcMachinesLibrary> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachinesLibrary](CAMIPC.MachinesLibrary.ICamIpcMachinesLibrary.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineInfo](CAMIPC.Machine.ICamIpcMachineInfo.md)\>\>

### <a id="CAMIPC_DotnetHelper_MachinesLibraryHelper_FindMachine_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachinesLibrary_ICamIpcMachinesLibrary__System_Guid_System_String_System_String_"></a> FindMachine\(ComWrapper<ICamIpcMachinesLibrary\>, Guid, string, string\)

Try to find best matching machine by guid, optional filePath and typeName

```csharp
public static ComWrapper<ICamIpcMachineInfo> FindMachine(this ComWrapper<ICamIpcMachinesLibrary> libCom, Guid guid, string filePath, string typeName)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachinesLibrary](CAMIPC.MachinesLibrary.ICamIpcMachinesLibrary.md)\>

`guid` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`typeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineInfo](CAMIPC.Machine.ICamIpcMachineInfo.md)\>

### <a id="CAMIPC_DotnetHelper_MachinesLibraryHelper_LoadMachineFromFile_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachinesLibrary_ICamIpcMachinesLibrary__System_String_System_String_"></a> LoadMachineFromFile\(ComWrapper<ICamIpcMachinesLibrary\>, string, string\)

Load machine info directly from a schema file, bypassing the machines search tree.
The file is read even when it is not registered in any scan folder and even when it
has no MachineRegistrator block (MachineMaker/DMC export). typeName selects the root
machine type; "" picks the first machine type in the file.

```csharp
public static ComWrapper<ICamIpcMachineInfo> LoadMachineFromFile(this ComWrapper<ICamIpcMachinesLibrary> libCom, string schemaFilePath, string typeName)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachinesLibrary](CAMIPC.MachinesLibrary.ICamIpcMachinesLibrary.md)\>

`schemaFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`typeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineInfo](CAMIPC.Machine.ICamIpcMachineInfo.md)\>

### <a id="CAMIPC_DotnetHelper_MachinesLibraryHelper_RemoveScanFolder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachinesLibrary_ICamIpcMachinesLibrary__System_String_"></a> RemoveScanFolder\(ComWrapper<ICamIpcMachinesLibrary\>, string\)

Remove a previously added user scan folder

```csharp
public static void RemoveScanFolder(this ComWrapper<ICamIpcMachinesLibrary> libCom, string path)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachinesLibrary](CAMIPC.MachinesLibrary.ICamIpcMachinesLibrary.md)\>

`path` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachinesLibraryHelper_Rescan_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachinesLibrary_ICamIpcMachinesLibrary__"></a> Rescan\(ComWrapper<ICamIpcMachinesLibrary\>\)

Re-index all scan folders from the file system without restarting CAM

```csharp
public static void Rescan(this ComWrapper<ICamIpcMachinesLibrary> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachinesLibrary](CAMIPC.MachinesLibrary.ICamIpcMachinesLibrary.md)\>

### <a id="CAMIPC_DotnetHelper_MachinesLibraryHelper_ScanFolders_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachinesLibrary_ICamIpcMachinesLibrary__"></a> ScanFolders\(ComWrapper<ICamIpcMachinesLibrary\>\)

Folders currently scanned for machine schemas. Not every machine of the library
comes from them - see [EnumerateMachines(ComWrapper\<ICamIpcMachinesLibrary\>)](CAMIPC.DotnetHelper.MachinesLibraryHelper.md#CAMIPC_DotnetHelper_MachinesLibraryHelper_EnumerateMachines_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachinesLibrary_ICamIpcMachinesLibrary__)

```csharp
public static ComWrapper<IListString> ScanFolders(this ComWrapper<ICamIpcMachinesLibrary> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachinesLibrary](CAMIPC.MachinesLibrary.ICamIpcMachinesLibrary.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IListString](CAMAPI.Generic.List.IListString.md)\>

