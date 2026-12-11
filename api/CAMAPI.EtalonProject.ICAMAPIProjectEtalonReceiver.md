# <a id="CAMAPI_EtalonProject_ICAMAPIProjectEtalonReceiver"></a> Interface ICAMAPIProjectEtalonReceiver

Namespace: [CAMAPI.EtalonProject](CAMAPI.EtalonProject.md)  
Assembly: CAMAPI.EtalonProject.dll  

```csharp
[Guid("79F26809-6972-48E2-8A8E-F2648B3A7FA1")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICAMAPIProjectEtalonReceiver
```

## Methods

### <a id="CAMAPI_EtalonProject_ICAMAPIProjectEtalonReceiver_BeginEtalonNode_System_String_System_String_System_Object_"></a> BeginEtalonNode\(string, string, object\)

```csharp
void BeginEtalonNode(string ID, string NodeType, object Value)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`NodeType` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="CAMAPI_EtalonProject_ICAMAPIProjectEtalonReceiver_EndEtalonNode"></a> EndEtalonNode\(\)

```csharp
void EndEtalonNode()
```

