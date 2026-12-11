# <a id="CAMAPI_GeometryModelForm_IExtensionGeomModelNodePopupBuildContext"></a> Interface IExtensionGeomModelNodePopupBuildContext

Namespace: [CAMAPI.GeometryModelForm](CAMAPI.GeometryModelForm.md)  
Assembly: CAMAPI.GeometryModelForm.dll  

```csharp
[Guid("31583BF4-7D4F-4748-B47E-438A631A0535")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IExtensionGeomModelNodePopupBuildContext
```

## Properties

### <a id="CAMAPI_GeometryModelForm_IExtensionGeomModelNodePopupBuildContext_ActiveProject"></a> ActiveProject

```csharp
ICamApiProject ActiveProject { get; set; }
```

#### Property Value

 [ICamApiProject](CAMAPI.Project.ICamApiProject.md)

### <a id="CAMAPI_GeometryModelForm_IExtensionGeomModelNodePopupBuildContext_NodePopup"></a> NodePopup

```csharp
ICamApiGeomModelNodePopup NodePopup { get; set; }
```

#### Property Value

 [ICamApiGeomModelNodePopup](CAMAPI.GeometryModelForm.ICamApiGeomModelNodePopup.md)

### <a id="CAMAPI_GeometryModelForm_IExtensionGeomModelNodePopupBuildContext_SelectedNode"></a> SelectedNode

```csharp
ICAMAPIGeometryTreeNode SelectedNode { get; set; }
```

#### Property Value

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

