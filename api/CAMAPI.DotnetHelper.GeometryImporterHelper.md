# <a id="CAMAPI_DotnetHelper_GeometryImporterHelper"></a> Class GeometryImporterHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICAMAPIGeometryImporter](CAMAPI.GeomImporter.ICAMAPIGeometryImporter.md)

```csharp
public static class GeometryImporterHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GeometryImporterHelper](CAMAPI.DotnetHelper.GeometryImporterHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_GeometryImporterHelper_GeometryModel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomImporter_ICAMAPIGeometryImporter__"></a> GeometryModel\(ComWrapper<ICAMAPIGeometryImporter\>\)

Geometry model where file will be imported

```csharp
public static ComWrapper<ICAMAPIGeometryModel> GeometryModel(this ComWrapper<ICAMAPIGeometryImporter> importerCom)
```

#### Parameters

`importerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryImporter](CAMAPI.GeomImporter.ICAMAPIGeometryImporter.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryImporterHelper_ImportDxfAsDrawing_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomImporter_ICAMAPIGeometryImporter__System_String_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> ImportDxfAsDrawing\(ComWrapper<ICAMAPIGeometryImporter\>, string, ComWrapper<ICAMAPIGeometryTreeNode\>\)

Imports a DXF file as a new SCAD drawing, the same way the Import button of the geometry panel does, and
returns the drawing node. The drawing goes into targetFolderCom (null means the model root) and is named
after the file, with a number when the name is taken. Throws if nothing can be imported.
[GetDrawingFolder(ComWrapper\<ICAMAPIGeometryTreeNode\>)](CAMAPI.DotnetHelper.GeometryTreeNodeHelper.md#CAMAPI_DotnetHelper_GeometryTreeNodeHelper_GetDrawingFolder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__) of the active node gives the folder the Import button would use.

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> ImportDxfAsDrawing(this ComWrapper<ICAMAPIGeometryImporter> importerCom, string dxfFilePath, ComWrapper<ICAMAPIGeometryTreeNode> targetFolderCom = null)
```

#### Parameters

`importerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryImporter](CAMAPI.GeomImporter.ICAMAPIGeometryImporter.md)\>

`dxfFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`targetFolderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryImporterHelper_ImportFile_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomImporter_ICAMAPIGeometryImporter__System_String_System_String_System_Boolean_"></a> ImportFile\(ComWrapper<ICAMAPIGeometryImporter\>, string, string, bool\)

Imports specified GeomFilePath file to the TargetFolder folder.
If ShowDialog is true, the import file window will appear.
When TargetFolder is empty, it imports to the current folder.

```csharp
[Obsolete("Use ImportFileAsNode, it returns the imported node")]
public static void ImportFile(this ComWrapper<ICAMAPIGeometryImporter> importerCom, string geomFilePath, string targetFolder, bool showDialog)
```

#### Parameters

`importerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryImporter](CAMAPI.GeomImporter.ICAMAPIGeometryImporter.md)\>

`geomFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`targetFolder` [string](https://learn.microsoft.com/dotnet/api/system.string)

`showDialog` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GeometryImporterHelper_ImportFileAsNode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomImporter_ICAMAPIGeometryImporter__System_String_System_String_System_Boolean_"></a> ImportFileAsNode\(ComWrapper<ICAMAPIGeometryImporter\>, string, string, bool\)

Imports specified GeomFilePath file to the TargetFolder folder and returns the node of the imported file.
When TargetFolder is empty, it imports to the current folder.
If ShowDialog is true, the import file window will appear.

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> ImportFileAsNode(this ComWrapper<ICAMAPIGeometryImporter> importerCom, string geomFilePath, string targetFolder, bool showDialog)
```

#### Parameters

`importerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryImporter](CAMAPI.GeomImporter.ICAMAPIGeometryImporter.md)\>

`geomFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`targetFolder` [string](https://learn.microsoft.com/dotnet/api/system.string)

`showDialog` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryImporterHelper_SetGeometryModel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomImporter_ICAMAPIGeometryImporter__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryModel__"></a> SetGeometryModel\(ComWrapper<ICAMAPIGeometryImporter\>, ComWrapper<ICAMAPIGeometryModel\>\)

Set geometry model where file will be imported

```csharp
public static void SetGeometryModel(this ComWrapper<ICAMAPIGeometryImporter> importerCom, ComWrapper<ICAMAPIGeometryModel> value)
```

#### Parameters

`importerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryImporter](CAMAPI.GeomImporter.ICAMAPIGeometryImporter.md)\>

`value` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

