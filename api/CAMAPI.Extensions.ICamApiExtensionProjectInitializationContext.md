# <a id="CAMAPI_Extensions_ICamApiExtensionProjectInitializationContext"></a> Interface ICamApiExtensionProjectInitializationContext

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("7F0B448C-2FD4-4F73-B9BD-2AA718695EAC")]
public interface ICamApiExtensionProjectInitializationContext
```

## Properties

### <a id="CAMAPI_Extensions_ICamApiExtensionProjectInitializationContext_ProjectDocumentId"></a> ProjectDocumentId

```csharp
string ProjectDocumentId { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_ICamApiExtensionProjectInitializationContext_ProjectInstance"></a> ProjectInstance

```csharp
ICamApiProject ProjectInstance { get; }
```

#### Property Value

 [ICamApiProject](CAMAPI.Project.ICamApiProject.md)

### <a id="CAMAPI_Extensions_ICamApiExtensionProjectInitializationContext_ProjectInstanceId"></a> ProjectInstanceId

```csharp
ulong ProjectInstanceId { get; }
```

#### Property Value

 [ulong](https://learn.microsoft.com/dotnet/api/system.uint64)

