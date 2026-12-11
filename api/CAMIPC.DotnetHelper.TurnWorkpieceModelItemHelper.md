# <a id="CAMIPC_DotnetHelper_TurnWorkpieceModelItemHelper"></a> Class TurnWorkpieceModelItemHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcTurnWorkpieceModelItem](CAMIPC.ModelFormerTypes.ICamIpcTurnWorkpieceModelItem.md)

```csharp
public static class TurnWorkpieceModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TurnWorkpieceModelItemHelper](CAMIPC.DotnetHelper.TurnWorkpieceModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_TurnWorkpieceModelItemHelper_GetAxis_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcTurnWorkpieceModelItem__"></a> GetAxis\(ComWrapper<ICamIpcTurnWorkpieceModelItem\>\)

Axis the solid of revolution is built around

```csharp
public static TCylinderAxisType GetAxis(this ComWrapper<ICamIpcTurnWorkpieceModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTurnWorkpieceModelItem](CAMIPC.ModelFormerTypes.ICamIpcTurnWorkpieceModelItem.md)\>

#### Returns

 [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

### <a id="CAMIPC_DotnetHelper_TurnWorkpieceModelItemHelper_GetCenterIsCenterOfBox_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcTurnWorkpieceModelItem__"></a> GetCenterIsCenterOfBox\(ComWrapper<ICamIpcTurnWorkpieceModelItem\>\)

Place the workpiece center at the center of the part bounding box

```csharp
public static bool GetCenterIsCenterOfBox(this ComWrapper<ICamIpcTurnWorkpieceModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTurnWorkpieceModelItem](CAMIPC.ModelFormerTypes.ICamIpcTurnWorkpieceModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_TurnWorkpieceModelItemHelper_GetStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcTurnWorkpieceModelItem__"></a> GetStock\(ComWrapper<ICamIpcTurnWorkpieceModelItem\>\)

Uniform stock offset added to the envelope

```csharp
public static double GetStock(this ComWrapper<ICamIpcTurnWorkpieceModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTurnWorkpieceModelItem](CAMIPC.ModelFormerTypes.ICamIpcTurnWorkpieceModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_TurnWorkpieceModelItemHelper_SetAxis_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcTurnWorkpieceModelItem__CAMAPI_ModelFormerTypes_TCylinderAxisType_"></a> SetAxis\(ComWrapper<ICamIpcTurnWorkpieceModelItem\>, TCylinderAxisType\)

Axis the solid of revolution is built around

```csharp
public static void SetAxis(this ComWrapper<ICamIpcTurnWorkpieceModelItem> com, TCylinderAxisType axis)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTurnWorkpieceModelItem](CAMIPC.ModelFormerTypes.ICamIpcTurnWorkpieceModelItem.md)\>

`axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

### <a id="CAMIPC_DotnetHelper_TurnWorkpieceModelItemHelper_SetCenterIsCenterOfBox_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcTurnWorkpieceModelItem__System_Boolean_"></a> SetCenterIsCenterOfBox\(ComWrapper<ICamIpcTurnWorkpieceModelItem\>, bool\)

Place the workpiece center at the center of the part bounding box

```csharp
public static void SetCenterIsCenterOfBox(this ComWrapper<ICamIpcTurnWorkpieceModelItem> com, bool value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTurnWorkpieceModelItem](CAMIPC.ModelFormerTypes.ICamIpcTurnWorkpieceModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_TurnWorkpieceModelItemHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcTurnWorkpieceModelItem__System_Double_"></a> SetStock\(ComWrapper<ICamIpcTurnWorkpieceModelItem\>, double\)

Uniform stock offset added to the envelope

```csharp
public static void SetStock(this ComWrapper<ICamIpcTurnWorkpieceModelItem> com, double stock)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTurnWorkpieceModelItem](CAMIPC.ModelFormerTypes.ICamIpcTurnWorkpieceModelItem.md)\>

`stock` [double](https://learn.microsoft.com/dotnet/api/system.double)

