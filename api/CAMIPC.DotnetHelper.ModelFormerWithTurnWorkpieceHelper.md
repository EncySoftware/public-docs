# <a id="CAMIPC_DotnetHelper_ModelFormerWithTurnWorkpieceHelper"></a> Class ModelFormerWithTurnWorkpieceHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelFormerWithTurnWorkpiece](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithTurnWorkpiece.md)

```csharp
public static class ModelFormerWithTurnWorkpieceHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithTurnWorkpieceHelper](CAMIPC.DotnetHelper.ModelFormerWithTurnWorkpieceHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelFormerWithTurnWorkpieceHelper_AddTurnWorkpiece_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithTurnWorkpiece__CAMAPI_ModelFormerTypes_TCylinderAxisType_System_Boolean_"></a> AddTurnWorkpiece\(ComWrapper<ICamIpcModelFormerWithTurnWorkpiece\>, TCylinderAxisType, bool\)

Add a turn-envelope workpiece around the part.

```csharp
public static ComWrapper<ICamIpcTurnWorkpieceModelItem> AddTurnWorkpiece(this ComWrapper<ICamIpcModelFormerWithTurnWorkpiece> com, TCylinderAxisType axis, bool centerIsCenterOfBox)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithTurnWorkpiece](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithTurnWorkpiece.md)\>

`axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`centerIsCenterOfBox` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTurnWorkpieceModelItem](CAMIPC.ModelFormerTypes.ICamIpcTurnWorkpieceModelItem.md)\>

