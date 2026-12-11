# <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper"></a> Class CylinderPrimitiveModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)

```csharp
public static class CylinderPrimitiveModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CylinderPrimitiveModelItemHelper](CAMAPI.DotnetHelper.CylinderPrimitiveModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_AsHoleCylinderPrimitive_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__"></a> AsHoleCylinderPrimitive\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>\)

```csharp
public static ComWrapper<ICamApiHoleCylinderPrimitiveModelItem> AsHoleCylinderPrimitive(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylItemCom)
```

#### Parameters

`cylItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiHoleCylinderPrimitiveModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_AsSimpleCylinderPrimitive_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__"></a> AsSimpleCylinderPrimitive\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>\)

```csharp
public static ComWrapper<ICamApiSimpleCylinderPrimitiveModelItem> AsSimpleCylinderPrimitive(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylItemCom)
```

#### Parameters

`cylItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimpleCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiSimpleCylinderPrimitiveModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_GetAxis_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__"></a> GetAxis\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>\)

```csharp
public static TCylinderAxisType GetAxis(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylPrimitiveCom)
```

#### Parameters

`cylPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

#### Returns

 [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_GetCenterIsCenterOfBox_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__"></a> GetCenterIsCenterOfBox\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>\)

```csharp
public static bool GetCenterIsCenterOfBox(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylPrimitiveCom)
```

#### Parameters

`cylPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_GetHMaxStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__"></a> GetHMaxStock\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>\)

```csharp
public static double GetHMaxStock(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylPrimitiveCom)
```

#### Parameters

`cylPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_GetHMinStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__"></a> GetHMinStock\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>\)

```csharp
public static double GetHMinStock(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylPrimitiveCom)
```

#### Parameters

`cylPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_GetHoleRadStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__"></a> GetHoleRadStock\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>\)

```csharp
public static double GetHoleRadStock(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylPrimitiveCom)
```

#### Parameters

`cylPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_GetHoleRadius_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__"></a> GetHoleRadius\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>\)

```csharp
public static double GetHoleRadius(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylPrimitiveCom)
```

#### Parameters

`cylPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_GetIsCircumscribedAroundBox_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__"></a> GetIsCircumscribedAroundBox\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>\)

Flag "described above box" that the workpiece window sets for a cylinder around geometry or around the part.
Always false for a cylinder from a center point.

```csharp
public static bool GetIsCircumscribedAroundBox(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylPrimitiveCom)
```

#### Parameters

`cylPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_GetLCS_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__"></a> GetLCS\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>\)

Current LCS matrix

```csharp
public static TST3DMatrix GetLCS(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylPrimitiveCom)
```

#### Parameters

`cylPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_GetLcsName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__"></a> GetLcsName\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>\)

Name of active CS from project CS list

```csharp
public static string GetLcsName(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylPrimitiveCom)
```

#### Parameters

`cylPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_GetRadStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__"></a> GetRadStock\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>\)

```csharp
public static double GetRadStock(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylPrimitiveCom)
```

#### Parameters

`cylPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_GetRadius_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__"></a> GetRadius\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>\)

```csharp
public static double GetRadius(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylPrimitiveCom)
```

#### Parameters

`cylPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_GetWithHole_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__"></a> GetWithHole\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>\)

```csharp
public static bool GetWithHole(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylPrimitiveCom)
```

#### Parameters

`cylPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_SetAxis_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__CAMAPI_ModelFormerTypes_TCylinderAxisType_"></a> SetAxis\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>, TCylinderAxisType\)

```csharp
public static void SetAxis(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylPrimitiveCom, TCylinderAxisType axisType)
```

#### Parameters

`cylPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

`axisType` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_SetCenterIsCenterOfBox_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__System_Boolean_"></a> SetCenterIsCenterOfBox\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>, bool\)

```csharp
public static void SetCenterIsCenterOfBox(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylPrimitiveCom, bool value)
```

#### Parameters

`cylPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_SetHMaxStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__System_Double_"></a> SetHMaxStock\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>, double\)

```csharp
public static void SetHMaxStock(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylPrimitiveCom, double value)
```

#### Parameters

`cylPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_SetHMinStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__System_Double_"></a> SetHMinStock\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>, double\)

```csharp
public static void SetHMinStock(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylPrimitiveCom, double value)
```

#### Parameters

`cylPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_SetHoleRadStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__System_Double_"></a> SetHoleRadStock\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>, double\)

```csharp
public static void SetHoleRadStock(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylPrimitiveCom, double value)
```

#### Parameters

`cylPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_SetHoleRadius_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__System_Double_"></a> SetHoleRadius\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>, double\)

```csharp
[Obsolete("HoleRadius is computed from geometry and cannot be set. This method is a no-op in the core implementation.")]
public static void SetHoleRadius(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylPrimitiveCom, double value)
```

#### Parameters

`cylPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_SetIsCircumscribedAroundBox_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__System_Boolean_"></a> SetIsCircumscribedAroundBox\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>, bool\)

Set the flag "described above box"; it does not change the cylinder geometry. Ignored for a cylinder from a
center point.

```csharp
public static void SetIsCircumscribedAroundBox(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylPrimitiveCom, bool value)
```

#### Parameters

`cylPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_SetLcsCustom_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__STTypes_TST3DMatrix_"></a> SetLcsCustom\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>, TST3DMatrix\)

Set a custom LCS by matrix

```csharp
public static void SetLcsCustom(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylPrimitiveCom, TST3DMatrix matrix)
```

#### Parameters

`cylPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_SetLcsName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__System_String_"></a> SetLcsName\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>, string\)

Select CS by name from project CS list

```csharp
public static void SetLcsName(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylPrimitiveCom, string name)
```

#### Parameters

`cylPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_SetRadStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__System_Double_"></a> SetRadStock\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>, double\)

```csharp
public static void SetRadStock(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylPrimitiveCom, double value)
```

#### Parameters

`cylPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CylinderPrimitiveModelItemHelper_SetWithHole_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem__System_Boolean_"></a> SetWithHole\(ComWrapper<ICamApiCylinderPrimitiveModelItem\>, bool\)

```csharp
public static void SetWithHole(this ComWrapper<ICamApiCylinderPrimitiveModelItem> cylPrimitiveCom, bool value)
```

#### Parameters

`cylPrimitiveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

