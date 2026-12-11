# <a id="CAMAPI_DotnetHelper_ModelFormerWithCastingPrimitiveHelper"></a> Class ModelFormerWithCastingPrimitiveHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerWithCastingPrimitive](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithCastingPrimitive.md)

```csharp
public static class ModelFormerWithCastingPrimitiveHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithCastingPrimitiveHelper](CAMAPI.DotnetHelper.ModelFormerWithCastingPrimitiveHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerWithCastingPrimitiveHelper_AddCasting_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCastingPrimitive__"></a> AddCasting\(ComWrapper<ICamApiModelFormerWithCastingPrimitive\>\)

Add a casting primitive — part geometry with uniform stock offset.

```csharp
public static ComWrapper<ICamApiCastingPrimitiveModelItem> AddCasting(this ComWrapper<ICamApiModelFormerWithCastingPrimitive> modelFormer)
```

#### Parameters

`modelFormer` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithCastingPrimitive](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithCastingPrimitive.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCastingPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCastingPrimitiveModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithCastingPrimitiveHelper_AsWithCastingPrimitive_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> AsWithCastingPrimitive\(ComWrapper<ICamApiModelFormer\>\)

```csharp
public static ComWrapper<ICamApiModelFormerWithCastingPrimitive> AsWithCastingPrimitive(this ComWrapper<ICamApiModelFormer> mfCom)
```

#### Parameters

`mfCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithCastingPrimitive](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithCastingPrimitive.md)\>

