# <a id="CAMAPI_TechnologyForm_IExtensionOperationPopupItemOnClickedContext"></a> Interface IExtensionOperationPopupItemOnClickedContext

Namespace: [CAMAPI.TechnologyForm](CAMAPI.TechnologyForm.md)  
Assembly: CAMAPI.TechnologyForm.dll  

```csharp
[Guid("DB641CA2-FEB0-4A45-AEF6-A78016DBD2DD")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IExtensionOperationPopupItemOnClickedContext
```

## Properties

### <a id="CAMAPI_TechnologyForm_IExtensionOperationPopupItemOnClickedContext_ActiveProject"></a> ActiveProject

```csharp
ICamApiProject ActiveProject { get; set; }
```

#### Property Value

 [ICamApiProject](CAMAPI.Project.ICamApiProject.md)

### <a id="CAMAPI_TechnologyForm_IExtensionOperationPopupItemOnClickedContext_PopupItem"></a> PopupItem

```csharp
ICamApiTechnologyFormOperationPopupItem PopupItem { get; set; }
```

#### Property Value

 [ICamApiTechnologyFormOperationPopupItem](CAMAPI.TechnologyForm.ICamApiTechnologyFormOperationPopupItem.md)

### <a id="CAMAPI_TechnologyForm_IExtensionOperationPopupItemOnClickedContext_SelectedOperation"></a> SelectedOperation

```csharp
ICamApiTechOperation SelectedOperation { get; set; }
```

#### Property Value

 [ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)

