# <a id="CAMAPI_DotnetHelper_SimpleBoxPrimitiveModelItem"></a> Class SimpleBoxPrimitiveModelItem

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiSimpleBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiSimpleBoxPrimitiveModelItem.md)

```csharp
public static class SimpleBoxPrimitiveModelItem
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SimpleBoxPrimitiveModelItem](CAMAPI.DotnetHelper.SimpleBoxPrimitiveModelItem.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_SimpleBoxPrimitiveModelItem_AsSimpleBoxPrimitive_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBoxPrimitiveModelItem__"></a> AsSimpleBoxPrimitive\(ComWrapper<ICamApiBoxPrimitiveModelItem\>\)

Cast a box primitive model item to [ICamApiSimpleBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiSimpleBoxPrimitiveModelItem.md)

```csharp
public static ComWrapper<ICamApiSimpleBoxPrimitiveModelItem> AsSimpleBoxPrimitive(this ComWrapper<ICamApiBoxPrimitiveModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiBoxPrimitiveModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimpleBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiSimpleBoxPrimitiveModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_SimpleBoxPrimitiveModelItem_GetCreationMethod_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSimpleBoxPrimitiveModelItem__"></a> GetCreationMethod\(ComWrapper<ICamApiSimpleBoxPrimitiveModelItem\>\)

Get creation method of simple box primitive

```csharp
public static TSimpleBoxPrimitiveCreationMethod GetCreationMethod(this ComWrapper<ICamApiSimpleBoxPrimitiveModelItem> boxPrimitiveCom)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimpleBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiSimpleBoxPrimitiveModelItem.md)\>

#### Returns

 [TSimpleBoxPrimitiveCreationMethod](CAMAPI.ModelFormerTypes.TSimpleBoxPrimitiveCreationMethod.md)

### <a id="CAMAPI_DotnetHelper_SimpleBoxPrimitiveModelItem_GetDimensions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSimpleBoxPrimitiveModelItem__"></a> GetDimensions\(ComWrapper<ICamApiSimpleBoxPrimitiveModelItem\>\)

Get dimension\second point of simple box primitive

```csharp
public static TST3DPoint GetDimensions(this ComWrapper<ICamApiSimpleBoxPrimitiveModelItem> boxPrimitiveCom)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimpleBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiSimpleBoxPrimitiveModelItem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_SimpleBoxPrimitiveModelItem_GetSecondPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSimpleBoxPrimitiveModelItem__"></a> GetSecondPoint\(ComWrapper<ICamApiSimpleBoxPrimitiveModelItem\>\)

Get dimension\second point of simple box primitive

```csharp
public static TST3DPoint GetSecondPoint(this ComWrapper<ICamApiSimpleBoxPrimitiveModelItem> boxPrimitiveCom)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimpleBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiSimpleBoxPrimitiveModelItem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_SimpleBoxPrimitiveModelItem_GetStartPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSimpleBoxPrimitiveModelItem__"></a> GetStartPoint\(ComWrapper<ICamApiSimpleBoxPrimitiveModelItem\>\)

Get start point of simple box primitive

```csharp
public static TST3DPoint GetStartPoint(this ComWrapper<ICamApiSimpleBoxPrimitiveModelItem> boxPrimitiveCom)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimpleBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiSimpleBoxPrimitiveModelItem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_SimpleBoxPrimitiveModelItem_SetAsCenterPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSimpleBoxPrimitiveModelItem__STTypes_TST3DPoint_System_Double_System_Double_System_Double_"></a> SetAsCenterPoint\(ComWrapper<ICamApiSimpleBoxPrimitiveModelItem\>, TST3DPoint, double, double, double\)

Set as center point

```csharp
public static void SetAsCenterPoint(this ComWrapper<ICamApiSimpleBoxPrimitiveModelItem> boxPrimitiveCom, TST3DPoint Centr, double dX, double dY, double dZ)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimpleBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiSimpleBoxPrimitiveModelItem.md)\>

`Centr` [TST3DPoint](STTypes.TST3DPoint.md)

`dX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dZ` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_SimpleBoxPrimitiveModelItem_SetAsCornerPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSimpleBoxPrimitiveModelItem__STTypes_TST3DPoint_System_Double_System_Double_System_Double_"></a> SetAsCornerPoint\(ComWrapper<ICamApiSimpleBoxPrimitiveModelItem\>, TST3DPoint, double, double, double\)

Set as corner point

```csharp
public static void SetAsCornerPoint(this ComWrapper<ICamApiSimpleBoxPrimitiveModelItem> boxPrimitiveCom, TST3DPoint Corner, double dX, double dY, double dZ)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimpleBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiSimpleBoxPrimitiveModelItem.md)\>

`Corner` [TST3DPoint](STTypes.TST3DPoint.md)

`dX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dZ` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_SimpleBoxPrimitiveModelItem_SetAsTwoPoints_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSimpleBoxPrimitiveModelItem__STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> SetAsTwoPoints\(ComWrapper<ICamApiSimpleBoxPrimitiveModelItem\>, TST3DPoint, TST3DPoint\)

Set as two points

```csharp
public static void SetAsTwoPoints(this ComWrapper<ICamApiSimpleBoxPrimitiveModelItem> boxPrimitiveCom, TST3DPoint P1, TST3DPoint P2)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimpleBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiSimpleBoxPrimitiveModelItem.md)\>

`P1` [TST3DPoint](STTypes.TST3DPoint.md)

`P2` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_SimpleBoxPrimitiveModelItem_SetCreationMethod_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSimpleBoxPrimitiveModelItem__CAMAPI_ModelFormerTypes_TSimpleBoxPrimitiveCreationMethod_"></a> SetCreationMethod\(ComWrapper<ICamApiSimpleBoxPrimitiveModelItem\>, TSimpleBoxPrimitiveCreationMethod\)

Set creation method of simple box primitive

```csharp
public static void SetCreationMethod(this ComWrapper<ICamApiSimpleBoxPrimitiveModelItem> boxPrimitiveCom, TSimpleBoxPrimitiveCreationMethod value)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimpleBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiSimpleBoxPrimitiveModelItem.md)\>

`value` [TSimpleBoxPrimitiveCreationMethod](CAMAPI.ModelFormerTypes.TSimpleBoxPrimitiveCreationMethod.md)

### <a id="CAMAPI_DotnetHelper_SimpleBoxPrimitiveModelItem_SetDimensions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSimpleBoxPrimitiveModelItem__STTypes_TST3DPoint_"></a> SetDimensions\(ComWrapper<ICamApiSimpleBoxPrimitiveModelItem\>, TST3DPoint\)

Set dimension\second point of simple box primitive

```csharp
public static void SetDimensions(this ComWrapper<ICamApiSimpleBoxPrimitiveModelItem> boxPrimitiveCom, TST3DPoint value)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimpleBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiSimpleBoxPrimitiveModelItem.md)\>

`value` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_SimpleBoxPrimitiveModelItem_SetSecondPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSimpleBoxPrimitiveModelItem__STTypes_TST3DPoint_"></a> SetSecondPoint\(ComWrapper<ICamApiSimpleBoxPrimitiveModelItem\>, TST3DPoint\)

Set dimension\second point of simple box primitive

```csharp
public static void SetSecondPoint(this ComWrapper<ICamApiSimpleBoxPrimitiveModelItem> boxPrimitiveCom, TST3DPoint value)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimpleBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiSimpleBoxPrimitiveModelItem.md)\>

`value` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_SimpleBoxPrimitiveModelItem_SetStartPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSimpleBoxPrimitiveModelItem__STTypes_TST3DPoint_"></a> SetStartPoint\(ComWrapper<ICamApiSimpleBoxPrimitiveModelItem\>, TST3DPoint\)

Set start point of simple box primitive

```csharp
public static void SetStartPoint(this ComWrapper<ICamApiSimpleBoxPrimitiveModelItem> boxPrimitiveCom, TST3DPoint value)
```

#### Parameters

`boxPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimpleBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiSimpleBoxPrimitiveModelItem.md)\>

`value` [TST3DPoint](STTypes.TST3DPoint.md)

