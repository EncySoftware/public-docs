# <a id="CAMAPI_DotnetHelper_ModelFormerWithTurnWorkpieceHelper"></a> Class ModelFormerWithTurnWorkpieceHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerWithTurnWorkpiece](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithTurnWorkpiece.md)

```csharp
public static class ModelFormerWithTurnWorkpieceHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithTurnWorkpieceHelper](CAMAPI.DotnetHelper.ModelFormerWithTurnWorkpieceHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerWithTurnWorkpieceHelper_AddTurnWorkpiece_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithTurnWorkpiece__CAMAPI_ModelFormerTypes_TCylinderAxisType_System_Boolean_"></a> AddTurnWorkpiece\(ComWrapper<ICamApiModelFormerWithTurnWorkpiece\>, TCylinderAxisType, bool\)

Add a turn-envelope workpiece around the part.

```csharp
public static ComWrapper<ICamApiTurnWorkpieceModelItem> AddTurnWorkpiece(this ComWrapper<ICamApiModelFormerWithTurnWorkpiece> modelFormer, TCylinderAxisType axis, bool centerIsCenterOfBox)
```

#### Parameters

`modelFormer` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithTurnWorkpiece](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithTurnWorkpiece.md)\>

`axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`centerIsCenterOfBox` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTurnWorkpieceModelItem](CAMAPI.ModelFormerTypes.ICamApiTurnWorkpieceModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithTurnWorkpieceHelper_AsWithTurnWorkpiece_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> AsWithTurnWorkpiece\(ComWrapper<ICamApiModelFormer\>\)

```csharp
public static ComWrapper<ICamApiModelFormerWithTurnWorkpiece> AsWithTurnWorkpiece(this ComWrapper<ICamApiModelFormer> mfCom)
```

#### Parameters

`mfCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithTurnWorkpiece](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithTurnWorkpiece.md)\>

