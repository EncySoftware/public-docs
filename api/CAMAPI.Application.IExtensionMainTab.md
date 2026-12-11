# <a id="CAMAPI_Application_IExtensionMainTab"></a> Interface IExtensionMainTab

Namespace: [CAMAPI.Application](CAMAPI.Application.md)  
Assembly: CAMAPI.Application.dll  

```csharp
[Guid("89567E00-394D-4557-B858-C9868381394B")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IExtensionMainTab
```

## Methods

### <a id="CAMAPI_Application_IExtensionMainTab_CreatePage_CAMAPI_Application_IExtensionMainTabContext_CAMAPI_ResultStatus_TResultStatus__"></a> CreatePage\(IExtensionMainTabContext, out TResultStatus\)

```csharp
void CreatePage(IExtensionMainTabContext Context, out TResultStatus ResultStatus)
```

#### Parameters

`Context` [IExtensionMainTabContext](CAMAPI.Application.IExtensionMainTabContext.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Application_IExtensionMainTab_DestroyPage_CAMAPI_Application_IExtensionMainTabContext_CAMAPI_ResultStatus_TResultStatus__"></a> DestroyPage\(IExtensionMainTabContext, out TResultStatus\)

```csharp
void DestroyPage(IExtensionMainTabContext Context, out TResultStatus ResultStatus)
```

#### Parameters

`Context` [IExtensionMainTabContext](CAMAPI.Application.IExtensionMainTabContext.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Application_IExtensionMainTab_OnHide_CAMAPI_Application_IExtensionMainTabContext_CAMAPI_ResultStatus_TResultStatus__"></a> OnHide\(IExtensionMainTabContext, out TResultStatus\)

```csharp
void OnHide(IExtensionMainTabContext Context, out TResultStatus ResultStatus)
```

#### Parameters

`Context` [IExtensionMainTabContext](CAMAPI.Application.IExtensionMainTabContext.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Application_IExtensionMainTab_OnShow_CAMAPI_Application_IExtensionMainTabContext_CAMAPI_ResultStatus_TResultStatus__"></a> OnShow\(IExtensionMainTabContext, out TResultStatus\)

```csharp
void OnShow(IExtensionMainTabContext Context, out TResultStatus ResultStatus)
```

#### Parameters

`Context` [IExtensionMainTabContext](CAMAPI.Application.IExtensionMainTabContext.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

