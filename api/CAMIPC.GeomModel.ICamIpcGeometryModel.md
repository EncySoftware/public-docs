# <a id="CAMIPC_GeomModel_ICamIpcGeometryModel"></a> Interface ICamIpcGeometryModel

Namespace: [CAMIPC.GeomModel](CAMIPC.GeomModel.md)  
Assembly: CAMIPC.GeomModel.dll  

```csharp
[Guid("DD2326EB-85A2-4E43-85F8-8ECDEB7378A0")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcGeometryModel
```

## Properties

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModel_ActiveNode"></a> ActiveNode

```csharp
ICamIpcGeometryTreeNode ActiveNode { get; set; }
```

#### Property Value

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModel_RootNode"></a> RootNode

```csharp
ICamIpcGeometryTreeNode RootNode { get; }
```

#### Property Value

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

## Methods

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModel_AddCadGroup_System_String_STTypes_TST3DMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddCadGroup\(string, TST3DMatrix, ref TExecuteContext\)

```csharp
ICamIpcGeometryTreeNode AddCadGroup(string Name, TST3DMatrix LCS, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`LCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModel_AddGroup_CAMIPC_GeomModel_ICamIpcGeometryTreeNode_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddGroup\(ICamIpcGeometryTreeNode, ref TExecuteContext\)

```csharp
ICamIpcGeometryTreeNode AddGroup(ICamIpcGeometryTreeNode Node, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Node` [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModel_AddScadDrawing_CAMIPC_GeomModel_ICamIpcGeometryTreeNode_System_String_STTypes_TST3DMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddScadDrawing\(ICamIpcGeometryTreeNode, string, TST3DMatrix, ref TExecuteContext\)

```csharp
ICamIpcGeometryTreeNode AddScadDrawing(ICamIpcGeometryTreeNode Parent, string Name, TST3DMatrix Matrix, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Parent` [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModel_CreateNesting_CAMIPC_GeomModel_ICamIpcGeometryTreeNode_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateNesting\(ICamIpcGeometryTreeNode, ref TExecuteContext\)

```csharp
ICamIpcGeometryTreeNode CreateNesting(ICamIpcGeometryTreeNode SourceNode, ref TExecuteContext ExecuteContext)
```

#### Parameters

`SourceNode` [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModel_DeleteNode_CAMIPC_GeomModel_ICamIpcGeometryTreeNode_CAMIPC_ExecuteContext_TExecuteContext__"></a> DeleteNode\(ICamIpcGeometryTreeNode, ref TExecuteContext\)

```csharp
void DeleteNode(ICamIpcGeometryTreeNode Node, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Node` [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModel_DeselectAll"></a> DeselectAll\(\)

```csharp
void DeselectAll()
```

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModel_ExportSelectedToDXF_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> ExportSelectedToDXF\(string, ref TExecuteContext\)

```csharp
void ExportSelectedToDXF(string FileName, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModel_ExportSelectedToOSD_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> ExportSelectedToOSD\(string, ref TExecuteContext\)

```csharp
void ExportSelectedToOSD(string FileName, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModel_ExportSelectedToSTL_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> ExportSelectedToSTL\(string, ref TExecuteContext\)

```csharp
void ExportSelectedToSTL(string FileName, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModel_ExportSelectedToStep_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> ExportSelectedToStep\(string, ref TExecuteContext\)

```csharp
void ExportSelectedToStep(string FileName, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModel_FindByFullName_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> FindByFullName\(string, ref TExecuteContext\)

```csharp
ICamIpcGeometryTreeNode FindByFullName(string FullName, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModel_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModel_GetNodes_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetNodes\(ref TExecuteContext\)

```csharp
ICamIpcGeometryTreeNodeIterator GetNodes(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcGeometryTreeNodeIterator](CAMIPC.GeomModel.ICamIpcGeometryTreeNodeIterator.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModel_RegisterHandler_System_String_CAMIPC_EventHandler_ICamIpcEventHandler_CAMIPC_EventHandler_ICamIpcEventListener_CAMIPC_ExecuteContext_TExecuteContext__"></a> RegisterHandler\(string, ICamIpcEventHandler, ICamIpcEventListener, ref TExecuteContext\)

```csharp
void RegisterHandler(string HandlerIdent, ICamIpcEventHandler Handler, ICamIpcEventListener Listener, ref TExecuteContext ExecuteContext)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Handler` [ICamIpcEventHandler](CAMIPC.EventHandler.ICamIpcEventHandler.md)

`Listener` [ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModel_SetVisibleByFullNames_CAMAPI_Generic_List_IListString_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetVisibleByFullNames\(IListString, bool, ref TExecuteContext\)

```csharp
void SetVisibleByFullNames(IListString FullNames, bool Visible, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FullNames` [IListString](CAMAPI.Generic.List.IListString.md)

`Visible` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModel_Transform_CAMIPC_GeomModel_ICamIpcGeometryTreeNode_STTypes_TST3DMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> Transform\(ICamIpcGeometryTreeNode, TST3DMatrix, ref TExecuteContext\)

```csharp
void Transform(ICamIpcGeometryTreeNode GeometryNode, TST3DMatrix Matrix, ref TExecuteContext ExecuteContext)
```

#### Parameters

`GeometryNode` [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

`Matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModel_UnregisterHandler_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> UnregisterHandler\(string, ref TExecuteContext\)

```csharp
void UnregisterHandler(string HandlerIdent, ref TExecuteContext ExecuteContext)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

