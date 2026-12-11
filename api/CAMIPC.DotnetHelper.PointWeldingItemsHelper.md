# <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper"></a> Class PointWeldingItemsHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for Point Welding item interfaces:
[ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md) and [ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md).

```csharp
public static class PointWeldingItemsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PointWeldingItemsHelper](CAMIPC.DotnetHelper.PointWeldingItemsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_GetFixVector_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingMoveItem__"></a> GetFixVector\(ComWrapper<ICamIpcPointWeldingMoveItem\>\)

```csharp
public static bool GetFixVector(this ComWrapper<ICamIpcPointWeldingMoveItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_GetFixVector_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem__"></a> GetFixVector\(ComWrapper<ICamIpcPointWeldingWeldItem\>\)

```csharp
public static bool GetFixVector(this ComWrapper<ICamIpcPointWeldingWeldItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_GetMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingMoveItem__"></a> GetMatrix\(ComWrapper<ICamIpcPointWeldingMoveItem\>\)

```csharp
public static TST3DMatrix GetMatrix(this ComWrapper<ICamIpcPointWeldingMoveItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_GetMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem__"></a> GetMatrix\(ComWrapper<ICamIpcPointWeldingWeldItem\>\)

```csharp
public static TST3DMatrix GetMatrix(this ComWrapper<ICamIpcPointWeldingWeldItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_GetMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingMoveItem__"></a> GetMotionType\(ComWrapper<ICamIpcPointWeldingMoveItem\>\)

```csharp
public static TModelFormerPointWeldingMotionType GetMotionType(this ComWrapper<ICamIpcPointWeldingMoveItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md)\>

#### Returns

 [TModelFormerPointWeldingMotionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingMotionType.md)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_GetMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem__"></a> GetMotionType\(ComWrapper<ICamIpcPointWeldingWeldItem\>\)

```csharp
public static TModelFormerPointWeldingMotionType GetMotionType(this ComWrapper<ICamIpcPointWeldingWeldItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md)\>

#### Returns

 [TModelFormerPointWeldingMotionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingMotionType.md)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_GetPointEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingMoveItem__"></a> GetPointEnabled\(ComWrapper<ICamIpcPointWeldingMoveItem\>\)

```csharp
public static bool GetPointEnabled(this ComWrapper<ICamIpcPointWeldingMoveItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_GetPointEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem__"></a> GetPointEnabled\(ComWrapper<ICamIpcPointWeldingWeldItem\>\)

```csharp
public static bool GetPointEnabled(this ComWrapper<ICamIpcPointWeldingWeldItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_GetPosAngle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingMoveItem__"></a> GetPosAngle\(ComWrapper<ICamIpcPointWeldingMoveItem\>\)

```csharp
public static double GetPosAngle(this ComWrapper<ICamIpcPointWeldingMoveItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_GetPosAngle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem__"></a> GetPosAngle\(ComWrapper<ICamIpcPointWeldingWeldItem\>\)

```csharp
public static double GetPosAngle(this ComWrapper<ICamIpcPointWeldingWeldItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_GetPosLength_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingMoveItem__"></a> GetPosLength\(ComWrapper<ICamIpcPointWeldingMoveItem\>\)

```csharp
public static double GetPosLength(this ComWrapper<ICamIpcPointWeldingMoveItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_GetPosLength_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem__"></a> GetPosLength\(ComWrapper<ICamIpcPointWeldingWeldItem\>\)

```csharp
public static double GetPosLength(this ComWrapper<ICamIpcPointWeldingWeldItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_GetPositionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingMoveItem__"></a> GetPositionType\(ComWrapper<ICamIpcPointWeldingMoveItem\>\)

```csharp
public static TModelFormerPointWeldingPositionType GetPositionType(this ComWrapper<ICamIpcPointWeldingMoveItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md)\>

#### Returns

 [TModelFormerPointWeldingPositionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingPositionType.md)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_GetPositionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem__"></a> GetPositionType\(ComWrapper<ICamIpcPointWeldingWeldItem\>\)

```csharp
public static TModelFormerPointWeldingPositionType GetPositionType(this ComWrapper<ICamIpcPointWeldingWeldItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md)\>

#### Returns

 [TModelFormerPointWeldingPositionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingPositionType.md)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_GetUse6D_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingMoveItem__"></a> GetUse6D\(ComWrapper<ICamIpcPointWeldingMoveItem\>\)

```csharp
public static bool GetUse6D(this ComWrapper<ICamIpcPointWeldingMoveItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_GetUse6D_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem__"></a> GetUse6D\(ComWrapper<ICamIpcPointWeldingWeldItem\>\)

```csharp
public static bool GetUse6D(this ComWrapper<ICamIpcPointWeldingWeldItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_SetFixVector_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingMoveItem__System_Boolean_"></a> SetFixVector\(ComWrapper<ICamIpcPointWeldingMoveItem\>, bool\)

```csharp
public static void SetFixVector(this ComWrapper<ICamIpcPointWeldingMoveItem> c, bool value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_SetFixVector_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem__System_Boolean_"></a> SetFixVector\(ComWrapper<ICamIpcPointWeldingWeldItem\>, bool\)

```csharp
public static void SetFixVector(this ComWrapper<ICamIpcPointWeldingWeldItem> c, bool value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_SetMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingMoveItem__STTypes_TST3DMatrix_"></a> SetMatrix\(ComWrapper<ICamIpcPointWeldingMoveItem\>, TST3DMatrix\)

```csharp
public static void SetMatrix(this ComWrapper<ICamIpcPointWeldingMoveItem> c, TST3DMatrix value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md)\>

`value` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_SetMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem__STTypes_TST3DMatrix_"></a> SetMatrix\(ComWrapper<ICamIpcPointWeldingWeldItem\>, TST3DMatrix\)

```csharp
public static void SetMatrix(this ComWrapper<ICamIpcPointWeldingWeldItem> c, TST3DMatrix value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md)\>

`value` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_SetMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingMoveItem__CAMAPI_ModelFormerTypes_TModelFormerPointWeldingMotionType_"></a> SetMotionType\(ComWrapper<ICamIpcPointWeldingMoveItem\>, TModelFormerPointWeldingMotionType\)

```csharp
public static void SetMotionType(this ComWrapper<ICamIpcPointWeldingMoveItem> c, TModelFormerPointWeldingMotionType value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md)\>

`value` [TModelFormerPointWeldingMotionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingMotionType.md)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_SetMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem__CAMAPI_ModelFormerTypes_TModelFormerPointWeldingMotionType_"></a> SetMotionType\(ComWrapper<ICamIpcPointWeldingWeldItem\>, TModelFormerPointWeldingMotionType\)

```csharp
public static void SetMotionType(this ComWrapper<ICamIpcPointWeldingWeldItem> c, TModelFormerPointWeldingMotionType value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md)\>

`value` [TModelFormerPointWeldingMotionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingMotionType.md)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_SetPointEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingMoveItem__System_Boolean_"></a> SetPointEnabled\(ComWrapper<ICamIpcPointWeldingMoveItem\>, bool\)

```csharp
public static void SetPointEnabled(this ComWrapper<ICamIpcPointWeldingMoveItem> c, bool value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_SetPointEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem__System_Boolean_"></a> SetPointEnabled\(ComWrapper<ICamIpcPointWeldingWeldItem\>, bool\)

```csharp
public static void SetPointEnabled(this ComWrapper<ICamIpcPointWeldingWeldItem> c, bool value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_SetPosAngle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingMoveItem__System_Double_"></a> SetPosAngle\(ComWrapper<ICamIpcPointWeldingMoveItem\>, double\)

```csharp
public static void SetPosAngle(this ComWrapper<ICamIpcPointWeldingMoveItem> c, double value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_SetPosAngle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem__System_Double_"></a> SetPosAngle\(ComWrapper<ICamIpcPointWeldingWeldItem\>, double\)

```csharp
public static void SetPosAngle(this ComWrapper<ICamIpcPointWeldingWeldItem> c, double value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_SetPosLength_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingMoveItem__System_Double_"></a> SetPosLength\(ComWrapper<ICamIpcPointWeldingMoveItem\>, double\)

```csharp
public static void SetPosLength(this ComWrapper<ICamIpcPointWeldingMoveItem> c, double value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_SetPosLength_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem__System_Double_"></a> SetPosLength\(ComWrapper<ICamIpcPointWeldingWeldItem\>, double\)

```csharp
public static void SetPosLength(this ComWrapper<ICamIpcPointWeldingWeldItem> c, double value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_SetPositionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingMoveItem__CAMAPI_ModelFormerTypes_TModelFormerPointWeldingPositionType_"></a> SetPositionType\(ComWrapper<ICamIpcPointWeldingMoveItem\>, TModelFormerPointWeldingPositionType\)

```csharp
public static void SetPositionType(this ComWrapper<ICamIpcPointWeldingMoveItem> c, TModelFormerPointWeldingPositionType value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md)\>

`value` [TModelFormerPointWeldingPositionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingPositionType.md)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_SetPositionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem__CAMAPI_ModelFormerTypes_TModelFormerPointWeldingPositionType_"></a> SetPositionType\(ComWrapper<ICamIpcPointWeldingWeldItem\>, TModelFormerPointWeldingPositionType\)

```csharp
public static void SetPositionType(this ComWrapper<ICamIpcPointWeldingWeldItem> c, TModelFormerPointWeldingPositionType value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md)\>

`value` [TModelFormerPointWeldingPositionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingPositionType.md)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_SetUse6D_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingMoveItem__System_Boolean_"></a> SetUse6D\(ComWrapper<ICamIpcPointWeldingMoveItem\>, bool\)

```csharp
public static void SetUse6D(this ComWrapper<ICamIpcPointWeldingMoveItem> c, bool value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PointWeldingItemsHelper_SetUse6D_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem__System_Boolean_"></a> SetUse6D\(ComWrapper<ICamIpcPointWeldingWeldItem\>, bool\)

```csharp
public static void SetUse6D(this ComWrapper<ICamIpcPointWeldingWeldItem> c, bool value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

