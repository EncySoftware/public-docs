# <a id="CAMAPI_Application_IExtensionModelFormerItems"></a> Interface IExtensionModelFormerItems

Namespace: [CAMAPI.Application](CAMAPI.Application.md)  
Assembly: CAMAPI.Application.dll  

```csharp
[Guid("F461D545-C0D9-40BC-9807-C73CAD1AEACE")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IExtensionModelFormerItems
```

## Methods

### <a id="CAMAPI_Application_IExtensionModelFormerItems_GetButtons_CAMAPI_Application_IExtensionModelFormerItemsContext_CAMAPI_Application_IExtensionModelFormerItemsButtons_CAMAPI_ResultStatus_TResultStatus__"></a> GetButtons\(IExtensionModelFormerItemsContext, IExtensionModelFormerItemsButtons, out TResultStatus\)

```csharp
void GetButtons(IExtensionModelFormerItemsContext Context, IExtensionModelFormerItemsButtons Buttons, out TResultStatus ResultStatus)
```

#### Parameters

`Context` [IExtensionModelFormerItemsContext](CAMAPI.Application.IExtensionModelFormerItemsContext.md)

`Buttons` [IExtensionModelFormerItemsButtons](CAMAPI.Application.IExtensionModelFormerItemsButtons.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Application_IExtensionModelFormerItems_OnClick_System_String_CAMAPI_Application_IExtensionModelFormerItemsContext_CAMAPI_ResultStatus_TResultStatus__"></a> OnClick\(string, IExtensionModelFormerItemsContext, out TResultStatus\)

```csharp
void OnClick(string ButtonId, IExtensionModelFormerItemsContext Context, out TResultStatus ResultStatus)
```

#### Parameters

`ButtonId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Context` [IExtensionModelFormerItemsContext](CAMAPI.Application.IExtensionModelFormerItemsContext.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Application_IExtensionModelFormerItems_OnEdit_CAMAPI_ModelFormerTypes_ICamApiModelItem_CAMAPI_Application_IExtensionModelFormerItemsContext_CAMAPI_ResultStatus_TResultStatus__"></a> OnEdit\(ICamApiModelItem, IExtensionModelFormerItemsContext, out TResultStatus\)

```csharp
bool OnEdit(ICamApiModelItem ModelItem, IExtensionModelFormerItemsContext Context, out TResultStatus ResultStatus)
```

#### Parameters

`ModelItem` [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)

`Context` [IExtensionModelFormerItemsContext](CAMAPI.Application.IExtensionModelFormerItemsContext.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

