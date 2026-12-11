# <a id="CAMAPI_ToolAssemblies_ICamApiGTCImportResult"></a> Interface ICamApiGTCImportResult

Namespace: [CAMAPI.ToolAssemblies](CAMAPI.ToolAssemblies.md)  
Assembly: CAMAPI.ToolAssemblies.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("36D08EDE-27F3-4A8B-955A-E62D672F845D")]
public interface ICamApiGTCImportResult
```

## Properties

### <a id="CAMAPI_ToolAssemblies_ICamApiGTCImportResult_Components"></a> Components

```csharp
ICamApiToolComponentList Components { get; }
```

#### Property Value

 [ICamApiToolComponentList](CAMAPI.ToolAssemblies.ICamApiToolComponentList.md)

### <a id="CAMAPI_ToolAssemblies_ICamApiGTCImportResult_ComponentsLibrary"></a> ComponentsLibrary

```csharp
ICamApiComponentLibrary ComponentsLibrary { get; }
```

#### Property Value

 [ICamApiComponentLibrary](CAMAPI.ToolAssemblies.ICamApiComponentLibrary.md)

### <a id="CAMAPI_ToolAssemblies_ICamApiGTCImportResult_Tool_System_Int32_"></a> Tool\[int\]

```csharp
ICamApiMachineToolNode Tool[int Index] { get; }
```

#### Property Value

 [ICamApiMachineToolNode](CAMAPI.ToolAssemblies.ICamApiMachineToolNode.md)

### <a id="CAMAPI_ToolAssemblies_ICamApiGTCImportResult_ToolsCount"></a> ToolsCount

```csharp
int ToolsCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_ToolAssemblies_ICamApiGTCImportResult_GetInstallErrors"></a> GetInstallErrors\(\)

```csharp
IListString GetInstallErrors()
```

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

