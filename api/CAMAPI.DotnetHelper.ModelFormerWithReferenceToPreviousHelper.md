# <a id="CAMAPI_DotnetHelper_ModelFormerWithReferenceToPreviousHelper"></a> Class ModelFormerWithReferenceToPreviousHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerWithReferenceToPrevious](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithReferenceToPrevious.md)

```csharp
public static class ModelFormerWithReferenceToPreviousHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithReferenceToPreviousHelper](CAMAPI.DotnetHelper.ModelFormerWithReferenceToPreviousHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerWithReferenceToPreviousHelper_AddEmptyWorkpiece_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithReferenceToPrevious__"></a> AddEmptyWorkpiece\(ComWrapper<ICamApiModelFormerWithReferenceToPrevious\>\)

Add an empty workpiece item (no geometry — used as a placeholder when the workpiece is intentionally blank).

```csharp
public static ComWrapper<ICamApiEmptyWorkpieceModelItem> AddEmptyWorkpiece(this ComWrapper<ICamApiModelFormerWithReferenceToPrevious> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithReferenceToPrevious](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithReferenceToPrevious.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiEmptyWorkpieceModelItem](CAMAPI.ModelFormerTypes.ICamApiEmptyWorkpieceModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithReferenceToPreviousHelper_AddReference_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithReferenceToPrevious__CAMAPI_ModelFormerTypes_TModelFormerRefToPrevType_"></a> AddReference\(ComWrapper<ICamApiModelFormerWithReferenceToPrevious\>, TModelFormerRefToPrevType\)

```csharp
public static ComWrapper<ICamApiModelItemReference> AddReference(this ComWrapper<ICamApiModelFormerWithReferenceToPrevious> modelFormerWithReferenceToPreviousCom, TModelFormerRefToPrevType refType)
```

#### Parameters

`modelFormerWithReferenceToPreviousCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithReferenceToPrevious](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithReferenceToPrevious.md)\>

`refType` [TModelFormerRefToPrevType](CAMAPI.ModelFormerTypes.TModelFormerRefToPrevType.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItemReference](CAMAPI.ModelFormerTypes.ICamApiModelItemReference.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithReferenceToPreviousHelper_AsWithReferenceToPrevious_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> AsWithReferenceToPrevious\(ComWrapper<ICamApiModelFormer\>\)

```csharp
public static ComWrapper<ICamApiModelFormerWithReferenceToPrevious> AsWithReferenceToPrevious(this ComWrapper<ICamApiModelFormer> mfCom)
```

#### Parameters

`mfCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithReferenceToPrevious](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithReferenceToPrevious.md)\>

