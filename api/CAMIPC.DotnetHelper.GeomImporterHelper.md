# <a id="CAMIPC_DotnetHelper_GeomImporterHelper"></a> Class GeomImporterHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcGeometryImporter](CAMIPC.GeomImporter.ICamIpcGeometryImporter.md)

```csharp
public static class GeomImporterHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GeomImporterHelper](CAMIPC.DotnetHelper.GeomImporterHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_GeomImporterHelper_ImportDxfAsDrawing_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomImporter_ICamIpcGeometryImporter__System_String_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__"></a> ImportDxfAsDrawing\(ComWrapper<ICamIpcGeometryImporter\>, string, ComWrapper<ICamIpcGeometryTreeNode\>\)

Imports a DXF file as a new SCAD drawing, the same way the Import button of the geometry panel does, and
returns the drawing node. The drawing goes into targetFolderCom (null means the model root) and is named
after the file, with a number when the name is taken. Throws if nothing can be imported.
[GetDrawingFolder(ComWrapper\<ICamIpcGeometryTreeNode\>)](CAMIPC.DotnetHelper.GeometryTreeNodeHelper.md#CAMIPC_DotnetHelper_GeometryTreeNodeHelper_GetDrawingFolder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNode__) of the active node gives the folder the Import button would use.

```csharp
public static ComWrapper<ICamIpcGeometryTreeNode> ImportDxfAsDrawing(this ComWrapper<ICamIpcGeometryImporter> importer, string dxfFilePath, ComWrapper<ICamIpcGeometryTreeNode> targetFolderCom = null)
```

#### Parameters

`importer` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryImporter](CAMIPC.GeomImporter.ICamIpcGeometryImporter.md)\>

`dxfFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`targetFolderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

### <a id="CAMIPC_DotnetHelper_GeomImporterHelper_ImportFileAsNode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomImporter_ICamIpcGeometryImporter__System_String_System_String_System_Boolean_"></a> ImportFileAsNode\(ComWrapper<ICamIpcGeometryImporter\>, string, string, bool\)

Imports specified GeomFilePath file to the TargetFolder folder and returns the node of the imported file.
When TargetFolder is empty it imports to the current folder. If ShowDialog is true the import file window will appear.

```csharp
public static ComWrapper<ICamIpcGeometryTreeNode> ImportFileAsNode(this ComWrapper<ICamIpcGeometryImporter> importer, string geomFilePath, string targetFolder, bool showDialog)
```

#### Parameters

`importer` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryImporter](CAMIPC.GeomImporter.ICamIpcGeometryImporter.md)\>

`geomFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`targetFolder` [string](https://learn.microsoft.com/dotnet/api/system.string)

`showDialog` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

