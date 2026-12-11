# <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper"></a> Class Geom25DModelItemHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)

```csharp
public static class Geom25DModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Geom25DModelItemHelper](CAMIPC.DotnetHelper.Geom25DModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_ALevel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__"></a> ALevel\(ComWrapper<ICamIpcGeom25DModelItem\>\)

Whether the user-defined level is active

```csharp
public static bool ALevel(this ComWrapper<ICamIpcGeom25DModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_Angle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__"></a> Angle\(ComWrapper<ICamIpcGeom25DModelItem\>\)

Side wall slope angle (degrees)

```csharp
public static double Angle(this ComWrapper<ICamIpcGeom25DModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_BottomRadius_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__"></a> BottomRadius\(ComWrapper<ICamIpcGeom25DModelItem\>\)

Bottom rounding radius

```csharp
public static double BottomRadius(this ComWrapper<ICamIpcGeom25DModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_BottomRounding_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__"></a> BottomRounding\(ComWrapper<ICamIpcGeom25DModelItem\>\)

Whether the bottom rounding (chamfer) of the side is active

```csharp
public static bool BottomRounding(this ComWrapper<ICamIpcGeom25DModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_Bound_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__"></a> Bound\(ComWrapper<ICamIpcGeom25DModelItem\>\)

Whether the contour is a boundary

```csharp
public static bool Bound(this ComWrapper<ICamIpcGeom25DModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_Chamfer_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__"></a> Chamfer\(ComWrapper<ICamIpcGeom25DModelItem\>\)

Whether a chamfer is applied

```csharp
public static bool Chamfer(this ComWrapper<ICamIpcGeom25DModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_Cover_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__"></a> Cover\(ComWrapper<ICamIpcGeom25DModelItem\>\)

True = boss/cover; False = hole/pocket

```csharp
public static bool Cover(this ComWrapper<ICamIpcGeom25DModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_Inside_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__"></a> Inside\(ComWrapper<ICamIpcGeom25DModelItem\>\)

True = machine inside the boundary; False = outside

```csharp
public static bool Inside(this ComWrapper<ICamIpcGeom25DModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_Level_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__"></a> Level\(ComWrapper<ICamIpcGeom25DModelItem\>\)

Z-level value

```csharp
public static double Level(this ComWrapper<ICamIpcGeom25DModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_ProfMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__"></a> ProfMode\(ComWrapper<ICamIpcGeom25DModelItem\>\)

Profile mode (inner/outer cover/hole)

```csharp
public static TModelFormerGeom25DProfileMode ProfMode(this ComWrapper<ICamIpcGeom25DModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

#### Returns

 [TModelFormerGeom25DProfileMode](CAMIPC.ModelFormerTypes.TModelFormerGeom25DProfileMode.md)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_SetALevel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__System_Boolean_"></a> SetALevel\(ComWrapper<ICamIpcGeom25DModelItem\>, bool\)

Set whether the user-defined level is active

```csharp
public static void SetALevel(this ComWrapper<ICamIpcGeom25DModelItem> itemCom, bool value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_SetAngle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__System_Double_"></a> SetAngle\(ComWrapper<ICamIpcGeom25DModelItem\>, double\)

Set side wall slope angle (degrees)

```csharp
public static void SetAngle(this ComWrapper<ICamIpcGeom25DModelItem> itemCom, double value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_SetBottomRadius_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__System_Double_"></a> SetBottomRadius\(ComWrapper<ICamIpcGeom25DModelItem\>, double\)

Set bottom rounding radius

```csharp
public static void SetBottomRadius(this ComWrapper<ICamIpcGeom25DModelItem> itemCom, double value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_SetBottomRounding_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__System_Boolean_"></a> SetBottomRounding\(ComWrapper<ICamIpcGeom25DModelItem\>, bool\)

Set whether the bottom rounding (chamfer) of the side is active

```csharp
public static void SetBottomRounding(this ComWrapper<ICamIpcGeom25DModelItem> itemCom, bool value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_SetBound_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__System_Boolean_"></a> SetBound\(ComWrapper<ICamIpcGeom25DModelItem\>, bool\)

Set whether the contour is a boundary

```csharp
public static void SetBound(this ComWrapper<ICamIpcGeom25DModelItem> itemCom, bool value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_SetChamfer_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__System_Boolean_"></a> SetChamfer\(ComWrapper<ICamIpcGeom25DModelItem\>, bool\)

Set whether a chamfer is applied

```csharp
public static void SetChamfer(this ComWrapper<ICamIpcGeom25DModelItem> itemCom, bool value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_SetCover_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__System_Boolean_"></a> SetCover\(ComWrapper<ICamIpcGeom25DModelItem\>, bool\)

Set Cover (True = boss/cover; False = hole/pocket)

```csharp
public static void SetCover(this ComWrapper<ICamIpcGeom25DModelItem> itemCom, bool value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_SetInside_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__System_Boolean_"></a> SetInside\(ComWrapper<ICamIpcGeom25DModelItem\>, bool\)

Set whether to machine inside the boundary

```csharp
public static void SetInside(this ComWrapper<ICamIpcGeom25DModelItem> itemCom, bool value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_SetLevel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__System_Double_"></a> SetLevel\(ComWrapper<ICamIpcGeom25DModelItem\>, double\)

Set Z-level value

```csharp
public static void SetLevel(this ComWrapper<ICamIpcGeom25DModelItem> itemCom, double value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_SetProfMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__CAMIPC_ModelFormerTypes_TModelFormerGeom25DProfileMode_"></a> SetProfMode\(ComWrapper<ICamIpcGeom25DModelItem\>, TModelFormerGeom25DProfileMode\)

Set profile mode (inner/outer cover/hole)

```csharp
public static void SetProfMode(this ComWrapper<ICamIpcGeom25DModelItem> itemCom, TModelFormerGeom25DProfileMode value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

`value` [TModelFormerGeom25DProfileMode](CAMIPC.ModelFormerTypes.TModelFormerGeom25DProfileMode.md)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__System_Double_"></a> SetStock\(ComWrapper<ICamIpcGeom25DModelItem\>, double\)

Set machining stock offset

```csharp
public static void SetStock(this ComWrapper<ICamIpcGeom25DModelItem> itemCom, double value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_SetTopRadius_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__System_Double_"></a> SetTopRadius\(ComWrapper<ICamIpcGeom25DModelItem\>, double\)

Set top rounding radius

```csharp
public static void SetTopRadius(this ComWrapper<ICamIpcGeom25DModelItem> itemCom, double value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_SetTopRounding_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__System_Boolean_"></a> SetTopRounding\(ComWrapper<ICamIpcGeom25DModelItem\>, bool\)

Set whether the top rounding (chamfer) of the side is active

```csharp
public static void SetTopRounding(this ComWrapper<ICamIpcGeom25DModelItem> itemCom, bool value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_Stock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__"></a> Stock\(ComWrapper<ICamIpcGeom25DModelItem\>\)

Machining stock offset

```csharp
public static double Stock(this ComWrapper<ICamIpcGeom25DModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_TopRadius_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__"></a> TopRadius\(ComWrapper<ICamIpcGeom25DModelItem\>\)

Top rounding radius

```csharp
public static double TopRadius(this ComWrapper<ICamIpcGeom25DModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_Geom25DModelItemHelper_TopRounding_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeom25DModelItem__"></a> TopRounding\(ComWrapper<ICamIpcGeom25DModelItem\>\)

Whether the top rounding (chamfer) of the side is active

```csharp
public static bool TopRounding(this ComWrapper<ICamIpcGeom25DModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeom25DModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeom25DModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

