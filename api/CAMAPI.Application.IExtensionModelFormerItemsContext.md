# <a id="CAMAPI_Application_IExtensionModelFormerItemsContext"></a> Interface IExtensionModelFormerItemsContext

Namespace: [CAMAPI.Application](CAMAPI.Application.md)  
Assembly: CAMAPI.Application.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("9F01DF43-E29C-49C1-8A6E-EC506D02B183")]
public interface IExtensionModelFormerItemsContext
```

## Properties

### <a id="CAMAPI_Application_IExtensionModelFormerItemsContext_Application"></a> Application

```csharp
object Application { get; }
```

#### Property Value

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="CAMAPI_Application_IExtensionModelFormerItemsContext_CamApplication"></a> CamApplication

```csharp
ICamApiApplication CamApplication { get; }
```

#### Property Value

 [ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)

### <a id="CAMAPI_Application_IExtensionModelFormerItemsContext_IsModal"></a> IsModal

```csharp
bool IsModal { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Application_IExtensionModelFormerItemsContext_ModelFormer"></a> ModelFormer

```csharp
ICamApiModelFormer ModelFormer { get; }
```

#### Property Value

 [ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)

### <a id="CAMAPI_Application_IExtensionModelFormerItemsContext_ModelFormerType"></a> ModelFormerType

```csharp
TModelFormerType ModelFormerType { get; }
```

#### Property Value

 [TModelFormerType](CAMAPI.ModelFormerTypes.TModelFormerType.md)

### <a id="CAMAPI_Application_IExtensionModelFormerItemsContext_Operation"></a> Operation

```csharp
ICamApiTechOperation Operation { get; }
```

#### Property Value

 [ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)

