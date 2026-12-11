# <a id="CAMIPC_DotnetHelper_HoleCylinderPrimitiveModelItemHelper"></a> Class HoleCylinderPrimitiveModelItemHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcHoleCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcHoleCylinderPrimitiveModelItem.md)

```csharp
public static class HoleCylinderPrimitiveModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[HoleCylinderPrimitiveModelItemHelper](CAMIPC.DotnetHelper.HoleCylinderPrimitiveModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_HoleCylinderPrimitiveModelItemHelper_GetHoleRadStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleCylinderPrimitiveModelItem__"></a> GetHoleRadStock\(ComWrapper<ICamIpcHoleCylinderPrimitiveModelItem\>\)

Get hole rad stock

```csharp
public static double GetHoleRadStock(this ComWrapper<ICamIpcHoleCylinderPrimitiveModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcHoleCylinderPrimitiveModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_HoleCylinderPrimitiveModelItemHelper_GetHoleRadius_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleCylinderPrimitiveModelItem__"></a> GetHoleRadius\(ComWrapper<ICamIpcHoleCylinderPrimitiveModelItem\>\)

Get hole radius

```csharp
public static double GetHoleRadius(this ComWrapper<ICamIpcHoleCylinderPrimitiveModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcHoleCylinderPrimitiveModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_HoleCylinderPrimitiveModelItemHelper_GetWithHole_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleCylinderPrimitiveModelItem__"></a> GetWithHole\(ComWrapper<ICamIpcHoleCylinderPrimitiveModelItem\>\)

Get with hole

```csharp
public static bool GetWithHole(this ComWrapper<ICamIpcHoleCylinderPrimitiveModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcHoleCylinderPrimitiveModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_HoleCylinderPrimitiveModelItemHelper_SetHoleRadStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleCylinderPrimitiveModelItem__System_Double_"></a> SetHoleRadStock\(ComWrapper<ICamIpcHoleCylinderPrimitiveModelItem\>, double\)

Set hole rad stock

```csharp
public static void SetHoleRadStock(this ComWrapper<ICamIpcHoleCylinderPrimitiveModelItem> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcHoleCylinderPrimitiveModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_HoleCylinderPrimitiveModelItemHelper_SetHoleRadius_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleCylinderPrimitiveModelItem__System_Double_"></a> SetHoleRadius\(ComWrapper<ICamIpcHoleCylinderPrimitiveModelItem\>, double\)

Set hole radius

```csharp
[Obsolete("HoleRadius is computed from geometry and cannot be set. This method is a no-op in the core implementation.")]
public static void SetHoleRadius(this ComWrapper<ICamIpcHoleCylinderPrimitiveModelItem> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcHoleCylinderPrimitiveModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_HoleCylinderPrimitiveModelItemHelper_SetWithHole_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcHoleCylinderPrimitiveModelItem__System_Boolean_"></a> SetWithHole\(ComWrapper<ICamIpcHoleCylinderPrimitiveModelItem\>, bool\)

Set with hole

```csharp
public static void SetWithHole(this ComWrapper<ICamIpcHoleCylinderPrimitiveModelItem> com, bool value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcHoleCylinderPrimitiveModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

