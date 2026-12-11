# <a id="CAMIPC_DotnetHelper_SimpleBoxPrimitiveModelItemHelper"></a> Class SimpleBoxPrimitiveModelItemHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcSimpleBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcSimpleBoxPrimitiveModelItem.md)

```csharp
public static class SimpleBoxPrimitiveModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SimpleBoxPrimitiveModelItemHelper](CAMIPC.DotnetHelper.SimpleBoxPrimitiveModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_SimpleBoxPrimitiveModelItemHelper_GetCreationMethod_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSimpleBoxPrimitiveModelItem__"></a> GetCreationMethod\(ComWrapper<ICamIpcSimpleBoxPrimitiveModelItem\>\)

Get creation method

```csharp
public static TSimpleBoxPrimitiveCreationMethod GetCreationMethod(this ComWrapper<ICamIpcSimpleBoxPrimitiveModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimpleBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcSimpleBoxPrimitiveModelItem.md)\>

#### Returns

 [TSimpleBoxPrimitiveCreationMethod](CAMAPI.ModelFormerTypes.TSimpleBoxPrimitiveCreationMethod.md)

### <a id="CAMIPC_DotnetHelper_SimpleBoxPrimitiveModelItemHelper_GetDimensions_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSimpleBoxPrimitiveModelItem__"></a> GetDimensions\(ComWrapper<ICamIpcSimpleBoxPrimitiveModelItem\>\)

Get dimensions

```csharp
public static TST3DPoint GetDimensions(this ComWrapper<ICamIpcSimpleBoxPrimitiveModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimpleBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcSimpleBoxPrimitiveModelItem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_SimpleBoxPrimitiveModelItemHelper_GetSecondPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSimpleBoxPrimitiveModelItem__"></a> GetSecondPoint\(ComWrapper<ICamIpcSimpleBoxPrimitiveModelItem\>\)

Get second point

```csharp
public static TST3DPoint GetSecondPoint(this ComWrapper<ICamIpcSimpleBoxPrimitiveModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimpleBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcSimpleBoxPrimitiveModelItem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_SimpleBoxPrimitiveModelItemHelper_GetStartPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSimpleBoxPrimitiveModelItem__"></a> GetStartPoint\(ComWrapper<ICamIpcSimpleBoxPrimitiveModelItem\>\)

Get start point

```csharp
public static TST3DPoint GetStartPoint(this ComWrapper<ICamIpcSimpleBoxPrimitiveModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimpleBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcSimpleBoxPrimitiveModelItem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_SimpleBoxPrimitiveModelItemHelper_SetAsCenterPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSimpleBoxPrimitiveModelItem__STTypes_TST3DPoint_System_Double_System_Double_System_Double_"></a> SetAsCenterPoint\(ComWrapper<ICamIpcSimpleBoxPrimitiveModelItem\>, TST3DPoint, double, double, double\)

Set box from center point

```csharp
public static void SetAsCenterPoint(this ComWrapper<ICamIpcSimpleBoxPrimitiveModelItem> com, TST3DPoint centr, double dX, double dY, double dZ)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimpleBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcSimpleBoxPrimitiveModelItem.md)\>

`centr` [TST3DPoint](STTypes.TST3DPoint.md)

`dX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dZ` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_SimpleBoxPrimitiveModelItemHelper_SetAsCornerPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSimpleBoxPrimitiveModelItem__STTypes_TST3DPoint_System_Double_System_Double_System_Double_"></a> SetAsCornerPoint\(ComWrapper<ICamIpcSimpleBoxPrimitiveModelItem\>, TST3DPoint, double, double, double\)

Set box from corner point

```csharp
public static void SetAsCornerPoint(this ComWrapper<ICamIpcSimpleBoxPrimitiveModelItem> com, TST3DPoint corner, double dX, double dY, double dZ)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimpleBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcSimpleBoxPrimitiveModelItem.md)\>

`corner` [TST3DPoint](STTypes.TST3DPoint.md)

`dX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dZ` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_SimpleBoxPrimitiveModelItemHelper_SetAsTwoPoints_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSimpleBoxPrimitiveModelItem__STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> SetAsTwoPoints\(ComWrapper<ICamIpcSimpleBoxPrimitiveModelItem\>, TST3DPoint, TST3DPoint\)

Set box from two points

```csharp
public static void SetAsTwoPoints(this ComWrapper<ICamIpcSimpleBoxPrimitiveModelItem> com, TST3DPoint p1, TST3DPoint p2)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimpleBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcSimpleBoxPrimitiveModelItem.md)\>

`p1` [TST3DPoint](STTypes.TST3DPoint.md)

`p2` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_SimpleBoxPrimitiveModelItemHelper_SetCreationMethod_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSimpleBoxPrimitiveModelItem__CAMAPI_ModelFormerTypes_TSimpleBoxPrimitiveCreationMethod_"></a> SetCreationMethod\(ComWrapper<ICamIpcSimpleBoxPrimitiveModelItem\>, TSimpleBoxPrimitiveCreationMethod\)

Set creation method

```csharp
public static void SetCreationMethod(this ComWrapper<ICamIpcSimpleBoxPrimitiveModelItem> com, TSimpleBoxPrimitiveCreationMethod value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimpleBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcSimpleBoxPrimitiveModelItem.md)\>

`value` [TSimpleBoxPrimitiveCreationMethod](CAMAPI.ModelFormerTypes.TSimpleBoxPrimitiveCreationMethod.md)

### <a id="CAMIPC_DotnetHelper_SimpleBoxPrimitiveModelItemHelper_SetDimensions_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSimpleBoxPrimitiveModelItem__STTypes_TST3DPoint_"></a> SetDimensions\(ComWrapper<ICamIpcSimpleBoxPrimitiveModelItem\>, TST3DPoint\)

Set dimensions

```csharp
public static void SetDimensions(this ComWrapper<ICamIpcSimpleBoxPrimitiveModelItem> com, TST3DPoint value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimpleBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcSimpleBoxPrimitiveModelItem.md)\>

`value` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_SimpleBoxPrimitiveModelItemHelper_SetSecondPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSimpleBoxPrimitiveModelItem__STTypes_TST3DPoint_"></a> SetSecondPoint\(ComWrapper<ICamIpcSimpleBoxPrimitiveModelItem\>, TST3DPoint\)

Set second point

```csharp
public static void SetSecondPoint(this ComWrapper<ICamIpcSimpleBoxPrimitiveModelItem> com, TST3DPoint value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimpleBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcSimpleBoxPrimitiveModelItem.md)\>

`value` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_SimpleBoxPrimitiveModelItemHelper_SetStartPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSimpleBoxPrimitiveModelItem__STTypes_TST3DPoint_"></a> SetStartPoint\(ComWrapper<ICamIpcSimpleBoxPrimitiveModelItem\>, TST3DPoint\)

Set start point

```csharp
public static void SetStartPoint(this ComWrapper<ICamIpcSimpleBoxPrimitiveModelItem> com, TST3DPoint value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimpleBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcSimpleBoxPrimitiveModelItem.md)\>

`value` [TST3DPoint](STTypes.TST3DPoint.md)

