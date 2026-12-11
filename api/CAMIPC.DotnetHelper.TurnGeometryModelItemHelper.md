# <a id="CAMIPC_DotnetHelper_TurnGeometryModelItemHelper"></a> Class TurnGeometryModelItemHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcTurnGeometryModelItem](CAMIPC.ModelFormerTypes.ICamIpcTurnGeometryModelItem.md)

```csharp
public static class TurnGeometryModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TurnGeometryModelItemHelper](CAMIPC.DotnetHelper.TurnGeometryModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_TurnGeometryModelItemHelper_ProfileModeName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcTurnGeometryModelItem__"></a> ProfileModeName\(ComWrapper<ICamIpcTurnGeometryModelItem\>\)

Display-only caption derived from ProfileMode enum. Reading returns the current caption
("Ledge" by default, "Add Area"/"Sub Area" after SetProfileMode in Pascal).

```csharp
[Obsolete("ProfileModeName is a display-only caption derived from ProfileMode enum; setter has no persistent effect (overwritten by SetProfileMode and not saved through binary stream or XMLProp). Kept for ABI compat.")]
public static string ProfileModeName(this ComWrapper<ICamIpcTurnGeometryModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTurnGeometryModelItem](CAMIPC.ModelFormerTypes.ICamIpcTurnGeometryModelItem.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Remarks

Effectively read-only: kept for ABI/backwards compatibility.

### <a id="CAMIPC_DotnetHelper_TurnGeometryModelItemHelper_SetProfileModeName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcTurnGeometryModelItem__System_String_"></a> SetProfileModeName\(ComWrapper<ICamIpcTurnGeometryModelItem\>, string\)

No-op in practice: writes Pascal field <code>fProfModeName</code> directly, but the value is
overwritten on the next ProfileMode change and never persisted (no binary stream / XMLProp).

```csharp
[Obsolete("SetProfileModeName has no persistent effect — written value is overwritten by SetProfileMode and not saved. Kept for ABI compat.")]
public static void SetProfileModeName(this ComWrapper<ICamIpcTurnGeometryModelItem> itemCom, string value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTurnGeometryModelItem](CAMIPC.ModelFormerTypes.ICamIpcTurnGeometryModelItem.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_TurnGeometryModelItemHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcTurnGeometryModelItem__System_Double_"></a> SetStock\(ComWrapper<ICamIpcTurnGeometryModelItem\>, double\)

Set machining stock offset

```csharp
public static void SetStock(this ComWrapper<ICamIpcTurnGeometryModelItem> itemCom, double value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTurnGeometryModelItem](CAMIPC.ModelFormerTypes.ICamIpcTurnGeometryModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_TurnGeometryModelItemHelper_Stock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcTurnGeometryModelItem__"></a> Stock\(ComWrapper<ICamIpcTurnGeometryModelItem\>\)

Machining stock offset

```csharp
public static double Stock(this ComWrapper<ICamIpcTurnGeometryModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTurnGeometryModelItem](CAMIPC.ModelFormerTypes.ICamIpcTurnGeometryModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

