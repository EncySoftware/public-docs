# <a id="CAMAPI_DotnetHelper_TurnGeometryModelItemHelper"></a> Class TurnGeometryModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiTurnGeometryModelItem](CAMAPI.ModelFormerTypes.ICamApiTurnGeometryModelItem.md)

```csharp
public static class TurnGeometryModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TurnGeometryModelItemHelper](CAMAPI.DotnetHelper.TurnGeometryModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_TurnGeometryModelItemHelper_Axis_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiTurnGeometryModelItem__"></a> Axis\(ComWrapper<ICamApiTurnGeometryModelItem\>\)

Axis the item turns its curves around

```csharp
public static TTurnGeometryAxis Axis(this ComWrapper<ICamApiTurnGeometryModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTurnGeometryModelItem](CAMAPI.ModelFormerTypes.ICamApiTurnGeometryModelItem.md)\>

#### Returns

 [TTurnGeometryAxis](CAMAPI.ModelFormerTypes.TTurnGeometryAxis.md)

### <a id="CAMAPI_DotnetHelper_TurnGeometryModelItemHelper_ProfileModeName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiTurnGeometryModelItem__"></a> ProfileModeName\(ComWrapper<ICamApiTurnGeometryModelItem\>\)

Display-only caption derived from ProfileMode enum. Reading returns the current caption
("Ledge" by default, "Add Area"/"Sub Area" after SetProfileMode in Pascal).

```csharp
[Obsolete("ProfileModeName is a display-only caption derived from ProfileMode enum; setter has no persistent effect (overwritten by SetProfileMode and not saved through binary stream or XMLProp). Kept for ABI compat.")]
public static string ProfileModeName(this ComWrapper<ICamApiTurnGeometryModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTurnGeometryModelItem](CAMAPI.ModelFormerTypes.ICamApiTurnGeometryModelItem.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Remarks

Effectively read-only: kept for ABI/backwards compatibility.

### <a id="CAMAPI_DotnetHelper_TurnGeometryModelItemHelper_SetAxis_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiTurnGeometryModelItem__CAMAPI_ModelFormerTypes_TTurnGeometryAxis_"></a> SetAxis\(ComWrapper<ICamApiTurnGeometryModelItem\>, TTurnGeometryAxis\)

```csharp
public static void SetAxis(this ComWrapper<ICamApiTurnGeometryModelItem> itemCom, TTurnGeometryAxis value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTurnGeometryModelItem](CAMAPI.ModelFormerTypes.ICamApiTurnGeometryModelItem.md)\>

`value` [TTurnGeometryAxis](CAMAPI.ModelFormerTypes.TTurnGeometryAxis.md)

### <a id="CAMAPI_DotnetHelper_TurnGeometryModelItemHelper_SetProfileModeName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiTurnGeometryModelItem__System_String_"></a> SetProfileModeName\(ComWrapper<ICamApiTurnGeometryModelItem\>, string\)

No-op in practice: writes Pascal field <code>fProfModeName</code> directly, but the value is
overwritten on the next ProfileMode change and never persisted (no binary stream / XMLProp).

```csharp
[Obsolete("SetProfileModeName has no persistent effect — written value is overwritten by SetProfileMode and not saved. Kept for ABI compat.")]
public static void SetProfileModeName(this ComWrapper<ICamApiTurnGeometryModelItem> itemCom, string value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTurnGeometryModelItem](CAMAPI.ModelFormerTypes.ICamApiTurnGeometryModelItem.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_TurnGeometryModelItemHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiTurnGeometryModelItem__System_Double_"></a> SetStock\(ComWrapper<ICamApiTurnGeometryModelItem\>, double\)

```csharp
public static void SetStock(this ComWrapper<ICamApiTurnGeometryModelItem> itemCom, double value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTurnGeometryModelItem](CAMAPI.ModelFormerTypes.ICamApiTurnGeometryModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_TurnGeometryModelItemHelper_Stock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiTurnGeometryModelItem__"></a> Stock\(ComWrapper<ICamApiTurnGeometryModelItem\>\)

```csharp
public static double Stock(this ComWrapper<ICamApiTurnGeometryModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTurnGeometryModelItem](CAMAPI.ModelFormerTypes.ICamApiTurnGeometryModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

