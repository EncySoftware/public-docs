# <a id="CAMAPI_DotnetHelper_ModelFormerWithLatheContouringItemsHelper"></a> Class ModelFormerWithLatheContouringItemsHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerWithLatheContouringItems](CAMAPI.ModelFormerLatheTypes.ICamApiModelFormerWithLatheContouringItems.md).

```csharp
public static class ModelFormerWithLatheContouringItemsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithLatheContouringItemsHelper](CAMAPI.DotnetHelper.ModelFormerWithLatheContouringItemsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerWithLatheContouringItemsHelper_AddFacingItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiModelFormerWithLatheContouringItems__"></a> AddFacingItem\(ComWrapper<ICamApiModelFormerWithLatheContouringItems\>\)

Add a Facing item with default cycle (Offset Roughing) and default values.

```csharp
public static ComWrapper<ICamApiLatheContourFacingModelItem> AddFacingItem(this ComWrapper<ICamApiModelFormerWithLatheContouringItems> modelFormer)
```

#### Parameters

`modelFormer` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithLatheContouringItems](CAMAPI.ModelFormerLatheTypes.ICamApiModelFormerWithLatheContouringItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheContourFacingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiLatheContourFacingModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithLatheContouringItemsHelper_AddGroovingItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiModelFormerWithLatheContouringItems__"></a> AddGroovingItem\(ComWrapper<ICamApiModelFormerWithLatheContouringItems\>\)

Add a Grooving (TCommonGroovingModelItem) item with default cycle and default values.

```csharp
public static ComWrapper<ICamApiCommonGroovingModelItem> AddGroovingItem(this ComWrapper<ICamApiModelFormerWithLatheContouringItems> modelFormer)
```

#### Parameters

`modelFormer` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithLatheContouringItems](CAMAPI.ModelFormerLatheTypes.ICamApiModelFormerWithLatheContouringItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCommonGroovingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonGroovingModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithLatheContouringItemsHelper_AddShapeThreadingItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiModelFormerWithLatheContouringItems__"></a> AddShapeThreadingItem\(ComWrapper<ICamApiModelFormerWithLatheContouringItems\>\)

Add a Shape Threading (TCommonShapeThreadingModelItem) item with default cycle and default values.

```csharp
public static ComWrapper<ICamApiCommonShapeThreadingModelItem> AddShapeThreadingItem(this ComWrapper<ICamApiModelFormerWithLatheContouringItems> modelFormer)
```

#### Parameters

`modelFormer` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithLatheContouringItems](CAMAPI.ModelFormerLatheTypes.ICamApiModelFormerWithLatheContouringItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCommonShapeThreadingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonShapeThreadingModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithLatheContouringItemsHelper_AddThreadingItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiModelFormerWithLatheContouringItems__"></a> AddThreadingItem\(ComWrapper<ICamApiModelFormerWithLatheContouringItems\>\)

Add a Threading (TCommonThreadingModelItem) item with default cycle and default values.

```csharp
public static ComWrapper<ICamApiCommonThreadingModelItem> AddThreadingItem(this ComWrapper<ICamApiModelFormerWithLatheContouringItems> modelFormer)
```

#### Parameters

`modelFormer` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithLatheContouringItems](CAMAPI.ModelFormerLatheTypes.ICamApiModelFormerWithLatheContouringItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCommonThreadingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonThreadingModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithLatheContouringItemsHelper_AddTurningItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiModelFormerWithLatheContouringItems__"></a> AddTurningItem\(ComWrapper<ICamApiModelFormerWithLatheContouringItems\>\)

Add a Turning (TCommonTurningModelItem) item with default cycle (Roughing Advanced) and default values.

```csharp
public static ComWrapper<ICamApiCommonTurningModelItem> AddTurningItem(this ComWrapper<ICamApiModelFormerWithLatheContouringItems> modelFormer)
```

#### Parameters

`modelFormer` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithLatheContouringItems](CAMAPI.ModelFormerLatheTypes.ICamApiModelFormerWithLatheContouringItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCommonTurningModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonTurningModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithLatheContouringItemsHelper_AsWithLatheContouringItems_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> AsWithLatheContouringItems\(ComWrapper<ICamApiModelFormer\>\)

```csharp
public static ComWrapper<ICamApiModelFormerWithLatheContouringItems> AsWithLatheContouringItems(this ComWrapper<ICamApiModelFormer> mfCom)
```

#### Parameters

`mfCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithLatheContouringItems](CAMAPI.ModelFormerLatheTypes.ICamApiModelFormerWithLatheContouringItems.md)\>

