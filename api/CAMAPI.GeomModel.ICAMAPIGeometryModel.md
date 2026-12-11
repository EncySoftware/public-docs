# <a id="CAMAPI_GeomModel_ICAMAPIGeometryModel"></a> Interface ICAMAPIGeometryModel

Namespace: [CAMAPI.GeomModel](CAMAPI.GeomModel.md)  
Assembly: CAMAPI.GeomModel.dll  

```csharp
[Guid("451AFC68-4395-461D-9C18-E6D202793E17")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICAMAPIGeometryModel
```

## Properties

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryModel_ActiveNode"></a> ActiveNode

```csharp
ICAMAPIGeometryTreeNode ActiveNode { get; set; }
```

#### Property Value

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryModel_RootNode"></a> RootNode

```csharp
ICAMAPIGeometryTreeNode RootNode { get; }
```

#### Property Value

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

## Methods

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryModel_AddCadGroup_System_String_STTypes_TST3DMatrix_CAMAPI_ResultStatus_TResultStatus__"></a> AddCadGroup\(string, TST3DMatrix, out TResultStatus\)

```csharp
ICAMAPIGeometryTreeNode AddCadGroup(string Name, TST3DMatrix LCS, out TResultStatus ret)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`LCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryModel_AddGroup_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_CAMAPI_ResultStatus_TResultStatus__"></a> AddGroup\(ICAMAPIGeometryTreeNode, out TResultStatus\)

```csharp
ICAMAPIGeometryTreeNode AddGroup(ICAMAPIGeometryTreeNode Node, out TResultStatus ret)
```

#### Parameters

`Node` [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryModel_AddScadDrawing_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_System_String_STTypes_TST3DMatrix_CAMAPI_ResultStatus_TResultStatus__"></a> AddScadDrawing\(ICAMAPIGeometryTreeNode, string, TST3DMatrix, out TResultStatus\)

```csharp
ICAMAPIGeometryTreeNode AddScadDrawing(ICAMAPIGeometryTreeNode Parent, string Name, TST3DMatrix Matrix, out TResultStatus status)
```

#### Parameters

`Parent` [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryModel_CreateNesting_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_CAMAPI_ResultStatus_TResultStatus__"></a> CreateNesting\(ICAMAPIGeometryTreeNode, out TResultStatus\)

```csharp
ICAMAPIGeometryTreeNode CreateNesting(ICAMAPIGeometryTreeNode SourceNode, out TResultStatus ret)
```

#### Parameters

`SourceNode` [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryModel_DeleteNode_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_CAMAPI_ResultStatus_TResultStatus__"></a> DeleteNode\(ICAMAPIGeometryTreeNode, out TResultStatus\)

```csharp
void DeleteNode(ICAMAPIGeometryTreeNode Node, out TResultStatus ret)
```

#### Parameters

`Node` [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryModel_DeselectAll"></a> DeselectAll\(\)

```csharp
void DeselectAll()
```

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryModel_ExportSelectedToDXF_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> ExportSelectedToDXF\(string, out TResultStatus\)

```csharp
void ExportSelectedToDXF(string FileName, out TResultStatus ret)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryModel_ExportSelectedToOSD_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> ExportSelectedToOSD\(string, out TResultStatus\)

```csharp
void ExportSelectedToOSD(string FileName, out TResultStatus ret)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryModel_ExportSelectedToSTL_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> ExportSelectedToSTL\(string, out TResultStatus\)

```csharp
void ExportSelectedToSTL(string FileName, out TResultStatus ret)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryModel_ExportSelectedToStep_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> ExportSelectedToStep\(string, out TResultStatus\)

```csharp
void ExportSelectedToStep(string FileName, out TResultStatus ret)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryModel_FindByFullName_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> FindByFullName\(string, out TResultStatus\)

```csharp
ICAMAPIGeometryTreeNode FindByFullName(string FullName, out TResultStatus ret)
```

#### Parameters

`FullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryModel_GetFaceListOfSelected_CAMAPI_ResultStatus_TResultStatus__"></a> GetFaceListOfSelected\(out TResultStatus\)

```csharp
ICamApiFaceList GetFaceListOfSelected(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryModel_GetNodes_CAMAPI_ResultStatus_TResultStatus__"></a> GetNodes\(out TResultStatus\)

```csharp
ICAMAPIGeometryTreeNodeIterator GetNodes(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICAMAPIGeometryTreeNodeIterator](CAMAPI.GeomModel.ICAMAPIGeometryTreeNodeIterator.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryModel_RegisterHandler_System_String_CAMAPI_EventHandler_ICamApiEventHandler_CAMAPI_Generic_List_IListString_CAMAPI_ResultStatus_TResultStatus__"></a> RegisterHandler\(string, ICamApiEventHandler, IListString, out TResultStatus\)

```csharp
void RegisterHandler(string HandlerIdent, ICamApiEventHandler Handler, IListString Events, out TResultStatus ret)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Handler` [ICamApiEventHandler](CAMAPI.EventHandler.ICamApiEventHandler.md)

`Events` [IListString](CAMAPI.Generic.List.IListString.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryModel_SaveToEtalonReceiver_CAMAPI_EtalonProject_ICAMAPIProjectEtalonReceiver_CAMAPI_ResultStatus_TResultStatus__"></a> SaveToEtalonReceiver\(ICAMAPIProjectEtalonReceiver, out TResultStatus\)

```csharp
void SaveToEtalonReceiver(ICAMAPIProjectEtalonReceiver EtalonReceiver, out TResultStatus ret)
```

#### Parameters

`EtalonReceiver` [ICAMAPIProjectEtalonReceiver](CAMAPI.EtalonProject.ICAMAPIProjectEtalonReceiver.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryModel_SetVisibleByFullNames_CAMAPI_Generic_List_IListString_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> SetVisibleByFullNames\(IListString, bool, out TResultStatus\)

```csharp
void SetVisibleByFullNames(IListString FullNames, bool Visible, out TResultStatus status)
```

#### Parameters

`FullNames` [IListString](CAMAPI.Generic.List.IListString.md)

`Visible` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryModel_Transform_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_STTypes_TST3DMatrix_"></a> Transform\(ICAMAPIGeometryTreeNode, TST3DMatrix\)

```csharp
TResultStatus Transform(ICAMAPIGeometryTreeNode GeometryNode, TST3DMatrix Matrix)
```

#### Parameters

`GeometryNode` [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

`Matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_GeomModel_ICAMAPIGeometryModel_UnregisterHandler_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> UnregisterHandler\(string, out TResultStatus\)

```csharp
void UnregisterHandler(string HandlerIdent, out TResultStatus ret)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

