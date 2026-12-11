# <a id="CAMIPC_MachinesLibrary_ICamIpcMachinesLibrary"></a> Interface ICamIpcMachinesLibrary

Namespace: [CAMIPC.MachinesLibrary](CAMIPC.MachinesLibrary.md)  
Assembly: CAMIPC.MachinesLibrary.dll  

```csharp
[Guid("90BF22A4-5253-46D1-AF7F-32E92EF5319B")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMachinesLibrary
```

## Properties

### <a id="CAMIPC_MachinesLibrary_ICamIpcMachinesLibrary_CurrentMachine"></a> CurrentMachine

```csharp
ICamIpcMachineInfo CurrentMachine { get; }
```

#### Property Value

 [ICamIpcMachineInfo](CAMIPC.Machine.ICamIpcMachineInfo.md)

## Methods

### <a id="CAMIPC_MachinesLibrary_ICamIpcMachinesLibrary_AddScanFolder_System_String_"></a> AddScanFolder\(string\)

```csharp
void AddScanFolder(string Path)
```

#### Parameters

`Path` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachinesLibrary_ICamIpcMachinesLibrary_FindMachine_System_Guid_System_String_System_String_"></a> FindMachine\(Guid, string, string\)

```csharp
ICamIpcMachineInfo FindMachine(Guid Guid, string FilePath, string TypeName)
```

#### Parameters

`Guid` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`TypeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamIpcMachineInfo](CAMIPC.Machine.ICamIpcMachineInfo.md)

### <a id="CAMIPC_MachinesLibrary_ICamIpcMachinesLibrary_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachinesLibrary_ICamIpcMachinesLibrary_GetMachines"></a> GetMachines\(\)

```csharp
ICamIpcMachineInfoIterator GetMachines()
```

#### Returns

 [ICamIpcMachineInfoIterator](CAMIPC.MachinesLibrary.ICamIpcMachineInfoIterator.md)

### <a id="CAMIPC_MachinesLibrary_ICamIpcMachinesLibrary_GetScanFolders"></a> GetScanFolders\(\)

```csharp
IListString GetScanFolders()
```

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_MachinesLibrary_ICamIpcMachinesLibrary_LoadMachineFromFile_System_String_System_String_"></a> LoadMachineFromFile\(string, string\)

```csharp
ICamIpcMachineInfo LoadMachineFromFile(string SchemaFilePath, string TypeName)
```

#### Parameters

`SchemaFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`TypeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamIpcMachineInfo](CAMIPC.Machine.ICamIpcMachineInfo.md)

### <a id="CAMIPC_MachinesLibrary_ICamIpcMachinesLibrary_RemoveScanFolder_System_String_"></a> RemoveScanFolder\(string\)

```csharp
void RemoveScanFolder(string Path)
```

#### Parameters

`Path` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachinesLibrary_ICamIpcMachinesLibrary_Rescan"></a> Rescan\(\)

```csharp
void Rescan()
```

