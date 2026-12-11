# <a id="CAMAPI_GeometryModelForm_IExtensionGeomModelNodePopupItemOnClickedContext"></a> Interface IExtensionGeomModelNodePopupItemOnClickedContext

Namespace: [CAMAPI.GeometryModelForm](CAMAPI.GeometryModelForm.md)  
Assembly: CAMAPI.GeometryModelForm.dll  

```csharp
[Guid("7D3776EE-78F3-4162-A7E1-AAD6D638993E")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IExtensionGeomModelNodePopupItemOnClickedContext
```

## Properties

### <a id="CAMAPI_GeometryModelForm_IExtensionGeomModelNodePopupItemOnClickedContext_ActiveProject"></a> ActiveProject

```csharp
ICamApiProject ActiveProject { get; set; }
```

#### Property Value

 [ICamApiProject](CAMAPI.Project.ICamApiProject.md)

### <a id="CAMAPI_GeometryModelForm_IExtensionGeomModelNodePopupItemOnClickedContext_PopupItem"></a> PopupItem

```csharp
ICamApiGeomModelNodePopupItem PopupItem { get; set; }
```

#### Property Value

 [ICamApiGeomModelNodePopupItem](CAMAPI.GeometryModelForm.ICamApiGeomModelNodePopupItem.md)

### <a id="CAMAPI_GeometryModelForm_IExtensionGeomModelNodePopupItemOnClickedContext_SelectedNode"></a> SelectedNode

```csharp
ICAMAPIGeometryTreeNode SelectedNode { get; set; }
```

#### Property Value

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

