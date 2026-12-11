# <a id="CAMAPI_TechnologyForm_IExtensionOperationPopupBuildContext"></a> Interface IExtensionOperationPopupBuildContext

Namespace: [CAMAPI.TechnologyForm](CAMAPI.TechnologyForm.md)  
Assembly: CAMAPI.TechnologyForm.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("E1E37C9E-FA80-44AA-B5FF-629CA91B7C1D")]
public interface IExtensionOperationPopupBuildContext
```

## Properties

### <a id="CAMAPI_TechnologyForm_IExtensionOperationPopupBuildContext_ActiveProject"></a> ActiveProject

```csharp
ICamApiProject ActiveProject { get; set; }
```

#### Property Value

 [ICamApiProject](CAMAPI.Project.ICamApiProject.md)

### <a id="CAMAPI_TechnologyForm_IExtensionOperationPopupBuildContext_OperationPopup"></a> OperationPopup

```csharp
ICamApiTechnologyFormOperationPopup OperationPopup { get; set; }
```

#### Property Value

 [ICamApiTechnologyFormOperationPopup](CAMAPI.TechnologyForm.ICamApiTechnologyFormOperationPopup.md)

### <a id="CAMAPI_TechnologyForm_IExtensionOperationPopupBuildContext_SelectedOperation"></a> SelectedOperation

```csharp
ICamApiTechOperation SelectedOperation { get; set; }
```

#### Property Value

 [ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)

