# <a id="CAMAPI_Extensions_IExtensionFactory"></a> Interface IExtensionFactory

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("23587BD2-A04F-47AC-B37E-AE0BA48ED05C")]
public interface IExtensionFactory
```

## Methods

### <a id="CAMAPI_Extensions_IExtensionFactory_Create_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> Create\(string, out TResultStatus\)

```csharp
IExtension Create(string ExtensionIdent, out TResultStatus ret)
```

#### Parameters

`ExtensionIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IExtension](CAMAPI.Extensions.IExtension.md)

### <a id="CAMAPI_Extensions_IExtensionFactory_OnLibraryRegistered_CAMAPI_Extensions_IExtensionFactoryContext_CAMAPI_ResultStatus_TResultStatus__"></a> OnLibraryRegistered\(IExtensionFactoryContext, out TResultStatus\)

```csharp
void OnLibraryRegistered(IExtensionFactoryContext Context, out TResultStatus ret)
```

#### Parameters

`Context` [IExtensionFactoryContext](CAMAPI.Extensions.IExtensionFactoryContext.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Extensions_IExtensionFactory_OnLibraryUnRegistered_CAMAPI_Extensions_IExtensionFactoryContext_CAMAPI_ResultStatus_TResultStatus__"></a> OnLibraryUnRegistered\(IExtensionFactoryContext, out TResultStatus\)

```csharp
void OnLibraryUnRegistered(IExtensionFactoryContext Context, out TResultStatus ret)
```

#### Parameters

`Context` [IExtensionFactoryContext](CAMAPI.Extensions.IExtensionFactoryContext.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

