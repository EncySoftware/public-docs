# <a id="CAMIPC_ToolAssemblies_ICamIpcGTCImportResult"></a> Interface ICamIpcGTCImportResult

Namespace: [CAMIPC.ToolAssemblies](CAMIPC.ToolAssemblies.md)  
Assembly: CAMIPC.ToolAssemblies.dll  

```csharp
[Guid("05A15A79-12C6-4BB2-9AFD-43A313C92740")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcGTCImportResult
```

## Properties

### <a id="CAMIPC_ToolAssemblies_ICamIpcGTCImportResult_Components"></a> Components

```csharp
ICamIpcToolComponentList Components { get; }
```

#### Property Value

 [ICamIpcToolComponentList](CAMIPC.ToolAssemblies.ICamIpcToolComponentList.md)

### <a id="CAMIPC_ToolAssemblies_ICamIpcGTCImportResult_ComponentsLibrary"></a> ComponentsLibrary

```csharp
ICamIpcComponentLibrary ComponentsLibrary { get; }
```

#### Property Value

 [ICamIpcComponentLibrary](CAMIPC.ToolAssemblies.ICamIpcComponentLibrary.md)

### <a id="CAMIPC_ToolAssemblies_ICamIpcGTCImportResult_Tool_System_Int32_"></a> Tool\[int\]

```csharp
ICamIpcMachineToolNode Tool[int Index] { get; }
```

#### Property Value

 [ICamIpcMachineToolNode](CAMIPC.ToolAssemblies.ICamIpcMachineToolNode.md)

### <a id="CAMIPC_ToolAssemblies_ICamIpcGTCImportResult_ToolsCount"></a> ToolsCount

```csharp
int ToolsCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_ToolAssemblies_ICamIpcGTCImportResult_GetInstallErrors"></a> GetInstallErrors\(\)

```csharp
IListString GetInstallErrors()
```

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_ToolAssemblies_ICamIpcGTCImportResult_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

