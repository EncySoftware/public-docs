# <a id="CAMAPI_Extension_PLM_IPLMCAMProject"></a> Interface IPLMCAMProject

Namespace: [CAMAPI.Extension.PLM](CAMAPI.Extension.PLM.md)  
Assembly: CAMAPI.Extension.PLM.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("7CAF642B-A1CE-4645-AA63-C4C59BA00E68")]
public interface IPLMCAMProject
```

## Properties

### <a id="CAMAPI_Extension_PLM_IPLMCAMProject_Id"></a> Id

```csharp
string Id { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extension_PLM_IPLMCAMProject_NCFiles"></a> NCFiles

```csharp
IPLMFiles NCFiles { get; }
```

#### Property Value

 [IPLMFiles](CAMAPI.Extension.PLM.IPLMFiles.md)

### <a id="CAMAPI_Extension_PLM_IPLMCAMProject_OperationList"></a> OperationList

```csharp
IPLMOperationList OperationList { get; }
```

#### Property Value

 [IPLMOperationList](CAMAPI.Extension.PLM.IPLMOperationList.md)

### <a id="CAMAPI_Extension_PLM_IPLMCAMProject_ProjectFiles"></a> ProjectFiles

```csharp
IPLMCAMProjectFiles ProjectFiles { get; }
```

#### Property Value

 [IPLMCAMProjectFiles](CAMAPI.Extension.PLM.IPLMCAMProjectFiles.md)

### <a id="CAMAPI_Extension_PLM_IPLMCAMProject_ProjectPath"></a> ProjectPath

```csharp
string ProjectPath { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extension_PLM_IPLMCAMProject_ProjectPreview"></a> ProjectPreview

```csharp
string ProjectPreview { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extension_PLM_IPLMCAMProject_ReportFiles"></a> ReportFiles

```csharp
IPLMFiles ReportFiles { get; }
```

#### Property Value

 [IPLMFiles](CAMAPI.Extension.PLM.IPLMFiles.md)

### <a id="CAMAPI_Extension_PLM_IPLMCAMProject_ToolList"></a> ToolList

```csharp
IPLMToolList ToolList { get; }
```

#### Property Value

 [IPLMToolList](CAMAPI.Extension.PLM.IPLMToolList.md)

