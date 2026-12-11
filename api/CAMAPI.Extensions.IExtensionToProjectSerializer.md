# <a id="CAMAPI_Extensions_IExtensionToProjectSerializer"></a> Interface IExtensionToProjectSerializer

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("9235EC49-8D1A-4C1C-BC77-21E067CEA83F")]
public interface IExtensionToProjectSerializer
```

## Methods

### <a id="CAMAPI_Extensions_IExtensionToProjectSerializer_DeserializeFromProject_CAMAPI_Extensions_ICamApiExtensionProjectLoadContext_CAMAPI_ResultStatus_TResultStatus__"></a> DeserializeFromProject\(ICamApiExtensionProjectLoadContext, out TResultStatus\)

```csharp
void DeserializeFromProject(ICamApiExtensionProjectLoadContext LoadContext, out TResultStatus ResultStatus)
```

#### Parameters

`LoadContext` [ICamApiExtensionProjectLoadContext](CAMAPI.Extensions.ICamApiExtensionProjectLoadContext.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionToProjectSerializer_NewProjectInitialized_CAMAPI_Extensions_ICamApiExtensionProjectInitializationContext_CAMAPI_ResultStatus_TResultStatus__"></a> NewProjectInitialized\(ICamApiExtensionProjectInitializationContext, out TResultStatus\)

```csharp
void NewProjectInitialized(ICamApiExtensionProjectInitializationContext Context, out TResultStatus ResultStatus)
```

#### Parameters

`Context` [ICamApiExtensionProjectInitializationContext](CAMAPI.Extensions.ICamApiExtensionProjectInitializationContext.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionToProjectSerializer_ProjectFinalized_CAMAPI_Extensions_ICamApiExtensionProjectFinalizationContext_CAMAPI_ResultStatus_TResultStatus__"></a> ProjectFinalized\(ICamApiExtensionProjectFinalizationContext, out TResultStatus\)

```csharp
void ProjectFinalized(ICamApiExtensionProjectFinalizationContext Context, out TResultStatus ResultStatus)
```

#### Parameters

`Context` [ICamApiExtensionProjectFinalizationContext](CAMAPI.Extensions.ICamApiExtensionProjectFinalizationContext.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionToProjectSerializer_SerializeToProject_CAMAPI_Extensions_ICamApiExtensionProjectSaveContext_CAMAPI_ResultStatus_TResultStatus__"></a> SerializeToProject\(ICamApiExtensionProjectSaveContext, out TResultStatus\)

```csharp
void SerializeToProject(ICamApiExtensionProjectSaveContext SaveContext, out TResultStatus ResultStatus)
```

#### Parameters

`SaveContext` [ICamApiExtensionProjectSaveContext](CAMAPI.Extensions.ICamApiExtensionProjectSaveContext.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

