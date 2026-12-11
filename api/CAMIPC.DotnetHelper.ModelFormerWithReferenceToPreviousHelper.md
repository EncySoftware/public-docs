# <a id="CAMIPC_DotnetHelper_ModelFormerWithReferenceToPreviousHelper"></a> Class ModelFormerWithReferenceToPreviousHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelFormerWithReferenceToPrevious](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithReferenceToPrevious.md)

```csharp
public static class ModelFormerWithReferenceToPreviousHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithReferenceToPreviousHelper](CAMIPC.DotnetHelper.ModelFormerWithReferenceToPreviousHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelFormerWithReferenceToPreviousHelper_AddEmptyWorkpiece_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithReferenceToPrevious__"></a> AddEmptyWorkpiece\(ComWrapper<ICamIpcModelFormerWithReferenceToPrevious\>\)

Add an empty workpiece item (no geometry — used as a placeholder when the workpiece is intentionally blank).

```csharp
public static ComWrapper<ICamIpcEmptyWorkpieceModelItem> AddEmptyWorkpiece(this ComWrapper<ICamIpcModelFormerWithReferenceToPrevious> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithReferenceToPrevious](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithReferenceToPrevious.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEmptyWorkpieceModelItem](CAMIPC.ModelFormerTypes.ICamIpcEmptyWorkpieceModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithReferenceToPreviousHelper_AddReference_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithReferenceToPrevious__CAMAPI_ModelFormerTypes_TModelFormerRefToPrevType_"></a> AddReference\(ComWrapper<ICamIpcModelFormerWithReferenceToPrevious\>, TModelFormerRefToPrevType\)

Add a reference to a previous result (workpiece or machining result)

```csharp
public static ComWrapper<ICamIpcModelItemReference> AddReference(this ComWrapper<ICamIpcModelFormerWithReferenceToPrevious> com, TModelFormerRefToPrevType refType)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithReferenceToPrevious](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithReferenceToPrevious.md)\>

`refType` [TModelFormerRefToPrevType](CAMAPI.ModelFormerTypes.TModelFormerRefToPrevType.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelItemReference](CAMIPC.ModelFormerTypes.ICamIpcModelItemReference.md)\>

