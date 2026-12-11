# <a id="CAMIPC_GeomImporter_ICamIpcGeometryImporter"></a> Interface ICamIpcGeometryImporter

Namespace: [CAMIPC.GeomImporter](CAMIPC.GeomImporter.md)  
Assembly: CAMIPC.GeomImporter.dll  

```csharp
[Guid("1C351D55-36DB-45A0-96FC-E24430B15C14")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcGeometryImporter
```

## Methods

### <a id="CAMIPC_GeomImporter_ICamIpcGeometryImporter_GetGeometryModel_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetGeometryModel\(ref TExecuteContext\)

```csharp
ICamIpcGeometryModel GetGeometryModel(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcGeometryModel](CAMIPC.GeomModel.ICamIpcGeometryModel.md)

### <a id="CAMIPC_GeomImporter_ICamIpcGeometryImporter_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_GeomImporter_ICamIpcGeometryImporter_ImportDxfAsDrawing_System_String_CAMIPC_GeomModel_ICamIpcGeometryTreeNode_CAMIPC_ExecuteContext_TExecuteContext__"></a> ImportDxfAsDrawing\(string, ICamIpcGeometryTreeNode, ref TExecuteContext\)

```csharp
ICamIpcGeometryTreeNode ImportDxfAsDrawing(string DxfFilePath, ICamIpcGeometryTreeNode TargetFolder, ref TExecuteContext ExecuteContext)
```

#### Parameters

`DxfFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`TargetFolder` [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

### <a id="CAMIPC_GeomImporter_ICamIpcGeometryImporter_ImportFile_System_String_System_String_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> ImportFile\(string, string, bool, ref TExecuteContext\)

```csharp
void ImportFile(string GeomFilePath, string TargetFolder, bool ShowDialog, ref TExecuteContext ExecuteContext)
```

#### Parameters

`GeomFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`TargetFolder` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ShowDialog` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_GeomImporter_ICamIpcGeometryImporter_ImportFileAsNode_System_String_System_String_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> ImportFileAsNode\(string, string, bool, ref TExecuteContext\)

```csharp
ICamIpcGeometryTreeNode ImportFileAsNode(string GeomFilePath, string TargetFolder, bool ShowDialog, ref TExecuteContext ExecuteContext)
```

#### Parameters

`GeomFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`TargetFolder` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ShowDialog` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

