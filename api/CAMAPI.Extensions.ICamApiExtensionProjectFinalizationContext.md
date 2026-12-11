# <a id="CAMAPI_Extensions_ICamApiExtensionProjectFinalizationContext"></a> Interface ICamApiExtensionProjectFinalizationContext

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[Guid("D1068816-ABD3-4AAD-A6CF-9C32F3D72447")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiExtensionProjectFinalizationContext
```

## Properties

### <a id="CAMAPI_Extensions_ICamApiExtensionProjectFinalizationContext_ProjectDocumentId"></a> ProjectDocumentId

```csharp
string ProjectDocumentId { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_ICamApiExtensionProjectFinalizationContext_ProjectInstance"></a> ProjectInstance

```csharp
ICamApiProject ProjectInstance { get; }
```

#### Property Value

 [ICamApiProject](CAMAPI.Project.ICamApiProject.md)

### <a id="CAMAPI_Extensions_ICamApiExtensionProjectFinalizationContext_ProjectInstanceId"></a> ProjectInstanceId

```csharp
ulong ProjectInstanceId { get; }
```

#### Property Value

 [ulong](https://learn.microsoft.com/dotnet/api/system.uint64)

