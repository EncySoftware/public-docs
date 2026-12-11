# <a id="CAMAPI_GeomImporter_ICAMAPIGeometryImporter"></a> Interface ICAMAPIGeometryImporter

Namespace: [CAMAPI.GeomImporter](CAMAPI.GeomImporter.md)  
Assembly: CAMAPI.GeomImporter.dll  

```csharp
[Guid("BE5682AC-C883-4C6C-8B6C-D34A91709D90")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICAMAPIGeometryImporter
```

## Properties

### <a id="CAMAPI_GeomImporter_ICAMAPIGeometryImporter_GeometryModel"></a> GeometryModel

```csharp
ICAMAPIGeometryModel GeometryModel { get; set; }
```

#### Property Value

 [ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)

## Methods

### <a id="CAMAPI_GeomImporter_ICAMAPIGeometryImporter_ImportDxfAsDrawing_System_String_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_CAMAPI_ResultStatus_TResultStatus__"></a> ImportDxfAsDrawing\(string, ICAMAPIGeometryTreeNode, out TResultStatus\)

```csharp
ICAMAPIGeometryTreeNode ImportDxfAsDrawing(string DxfFilePath, ICAMAPIGeometryTreeNode TargetFolder, out TResultStatus ret)
```

#### Parameters

`DxfFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`TargetFolder` [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

### <a id="CAMAPI_GeomImporter_ICAMAPIGeometryImporter_ImportFile_System_String_System_String_System_Boolean_"></a> ImportFile\(string, string, bool\)

```csharp
TResultStatus ImportFile(string GeomFilePath, string TargetFolder, bool ShowDialog)
```

#### Parameters

`GeomFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`TargetFolder` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ShowDialog` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_GeomImporter_ICAMAPIGeometryImporter_ImportFileAsNode_System_String_System_String_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> ImportFileAsNode\(string, string, bool, out TResultStatus\)

```csharp
ICAMAPIGeometryTreeNode ImportFileAsNode(string GeomFilePath, string TargetFolder, bool ShowDialog, out TResultStatus ret)
```

#### Parameters

`GeomFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`TargetFolder` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ShowDialog` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

