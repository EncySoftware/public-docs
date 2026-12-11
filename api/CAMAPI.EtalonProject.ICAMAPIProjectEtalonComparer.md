# <a id="CAMAPI_EtalonProject_ICAMAPIProjectEtalonComparer"></a> Interface ICAMAPIProjectEtalonComparer

Namespace: [CAMAPI.EtalonProject](CAMAPI.EtalonProject.md)  
Assembly: CAMAPI.EtalonProject.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("AD81304C-6842-4FC9-8FA6-518693B37B9A")]
public interface ICAMAPIProjectEtalonComparer
```

## Properties

### <a id="CAMAPI_EtalonProject_ICAMAPIProjectEtalonComparer_DefaultLogMessages"></a> DefaultLogMessages

```csharp
string DefaultLogMessages { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_EtalonProject_ICAMAPIProjectEtalonComparer_IgnoredNodeTypesList"></a> IgnoredNodeTypesList

```csharp
string IgnoredNodeTypesList { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_EtalonProject_ICAMAPIProjectEtalonComparer_OnAddLogMessage"></a> OnAddLogMessage

```csharp
ICAMAPIEtalonComparerAddLogMessage OnAddLogMessage { get; set; }
```

#### Property Value

 [ICAMAPIEtalonComparerAddLogMessage](CAMAPI.EtalonProject.ICAMAPIEtalonComparerAddLogMessage.md)

## Methods

### <a id="CAMAPI_EtalonProject_ICAMAPIProjectEtalonComparer_CompareEtalons_CAMAPI_EtalonProject_ICAMAPIProjectEtalon_CAMAPI_EtalonProject_ICAMAPIProjectEtalon_"></a> CompareEtalons\(ICAMAPIProjectEtalon, ICAMAPIProjectEtalon\)

```csharp
bool CompareEtalons(ICAMAPIProjectEtalon pe1, ICAMAPIProjectEtalon pe2)
```

#### Parameters

`pe1` [ICAMAPIProjectEtalon](CAMAPI.EtalonProject.ICAMAPIProjectEtalon.md)

`pe2` [ICAMAPIProjectEtalon](CAMAPI.EtalonProject.ICAMAPIProjectEtalon.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

