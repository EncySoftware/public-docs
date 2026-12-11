# <a id="CAMIPC_DotnetHelper_ModelItemHelper"></a> Class ModelItemHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)

```csharp
public static class ModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelItemHelper](CAMIPC.DotnetHelper.ModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelItemHelper_ExtensionId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItem__"></a> ExtensionId\(ComWrapper<ICamIpcModelItem\>\)

Id of the extension of the model_former_items group that has added the item; empty - the extensions of the tab
edit it, else the built-in window.

```csharp
public static string ExtensionId(this ComWrapper<ICamIpcModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ModelItemHelper_IsSelected_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItem__"></a> IsSelected\(ComWrapper<ICamIpcModelItem\>\)

Item is selected in its model former — the selection the job assignment tree shows.

```csharp
public static bool IsSelected(this ComWrapper<ICamIpcModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ModelItemHelper_SetExtensionId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItem__System_String_"></a> SetExtensionId\(ComWrapper<ICamIpcModelItem\>, string\)

Set the id of the extension of the model_former_items group that edits the item.

```csharp
public static void SetExtensionId(this ComWrapper<ICamIpcModelItem> itemCom, string value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ModelItemHelper_SetIsSelected_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItem__System_Boolean_"></a> SetIsSelected\(ComWrapper<ICamIpcModelItem\>, bool\)

Select or deselect the item in its model former. Throws for an item that is not in the item list of a model former.

```csharp
public static void SetIsSelected(this ComWrapper<ICamIpcModelItem> itemCom, bool value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

