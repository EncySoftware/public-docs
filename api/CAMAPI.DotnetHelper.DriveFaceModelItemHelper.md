# <a id="CAMAPI_DotnetHelper_DriveFaceModelItemHelper"></a> Class DriveFaceModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiDriveFaceModelItem](CAMAPI.ModelFormerTypes.ICamApiDriveFaceModelItem.md)

```csharp
public static class DriveFaceModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DriveFaceModelItemHelper](CAMAPI.DotnetHelper.DriveFaceModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_DriveFaceModelItemHelper_AddFace_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem__System_String_"></a> AddFace\(ComWrapper<ICamApiDriveFaceModelItem\>, string\)

```csharp
public static void AddFace(this ComWrapper<ICamApiDriveFaceModelItem> itemCom, string faceFullName)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiDriveFaceModelItem](CAMAPI.ModelFormerTypes.ICamApiDriveFaceModelItem.md)\>

`faceFullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_DriveFaceModelItemHelper_AlternateFrontSide_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem__"></a> AlternateFrontSide\(ComWrapper<ICamApiDriveFaceModelItem\>\)

```csharp
public static bool AlternateFrontSide(this ComWrapper<ICamApiDriveFaceModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiDriveFaceModelItem](CAMAPI.ModelFormerTypes.ICamApiDriveFaceModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_DriveFaceModelItemHelper_AlternateStreamlines_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem__"></a> AlternateStreamlines\(ComWrapper<ICamApiDriveFaceModelItem\>\)

```csharp
public static bool AlternateStreamlines(this ComWrapper<ICamApiDriveFaceModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiDriveFaceModelItem](CAMAPI.ModelFormerTypes.ICamApiDriveFaceModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_DriveFaceModelItemHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem__"></a> Clear\(ComWrapper<ICamApiDriveFaceModelItem\>\)

```csharp
public static void Clear(this ComWrapper<ICamApiDriveFaceModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiDriveFaceModelItem](CAMAPI.ModelFormerTypes.ICamApiDriveFaceModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_DriveFaceModelItemHelper_CurvesDistribution_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem__"></a> CurvesDistribution\(ComWrapper<ICamApiDriveFaceModelItem\>\)

```csharp
public static TModelFormerCurveDistribution CurvesDistribution(this ComWrapper<ICamApiDriveFaceModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiDriveFaceModelItem](CAMAPI.ModelFormerTypes.ICamApiDriveFaceModelItem.md)\>

#### Returns

 [TModelFormerCurveDistribution](CAMAPI.ModelFormerTypes.TModelFormerCurveDistribution.md)

### <a id="CAMAPI_DotnetHelper_DriveFaceModelItemHelper_DeleteFace_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem__System_Int32_"></a> DeleteFace\(ComWrapper<ICamApiDriveFaceModelItem\>, int\)

```csharp
public static void DeleteFace(this ComWrapper<ICamApiDriveFaceModelItem> itemCom, int index)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiDriveFaceModelItem](CAMAPI.ModelFormerTypes.ICamApiDriveFaceModelItem.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_DriveFaceModelItemHelper_FacesCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem__"></a> FacesCount\(ComWrapper<ICamApiDriveFaceModelItem\>\)

```csharp
public static int FacesCount(this ComWrapper<ICamApiDriveFaceModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiDriveFaceModelItem](CAMAPI.ModelFormerTypes.ICamApiDriveFaceModelItem.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_DriveFaceModelItemHelper_IgnoreHoles_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem__"></a> IgnoreHoles\(ComWrapper<ICamApiDriveFaceModelItem\>\)

```csharp
public static bool IgnoreHoles(this ComWrapper<ICamApiDriveFaceModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiDriveFaceModelItem](CAMAPI.ModelFormerTypes.ICamApiDriveFaceModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_DriveFaceModelItemHelper_SetAlternateFrontSide_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem__System_Boolean_"></a> SetAlternateFrontSide\(ComWrapper<ICamApiDriveFaceModelItem\>, bool\)

```csharp
public static void SetAlternateFrontSide(this ComWrapper<ICamApiDriveFaceModelItem> itemCom, bool value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiDriveFaceModelItem](CAMAPI.ModelFormerTypes.ICamApiDriveFaceModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_DriveFaceModelItemHelper_SetAlternateStreamlines_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem__System_Boolean_"></a> SetAlternateStreamlines\(ComWrapper<ICamApiDriveFaceModelItem\>, bool\)

```csharp
public static void SetAlternateStreamlines(this ComWrapper<ICamApiDriveFaceModelItem> itemCom, bool value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiDriveFaceModelItem](CAMAPI.ModelFormerTypes.ICamApiDriveFaceModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_DriveFaceModelItemHelper_SetCurvesDistribution_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem__CAMAPI_ModelFormerTypes_TModelFormerCurveDistribution_"></a> SetCurvesDistribution\(ComWrapper<ICamApiDriveFaceModelItem\>, TModelFormerCurveDistribution\)

```csharp
public static void SetCurvesDistribution(this ComWrapper<ICamApiDriveFaceModelItem> itemCom, TModelFormerCurveDistribution value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiDriveFaceModelItem](CAMAPI.ModelFormerTypes.ICamApiDriveFaceModelItem.md)\>

`value` [TModelFormerCurveDistribution](CAMAPI.ModelFormerTypes.TModelFormerCurveDistribution.md)

### <a id="CAMAPI_DotnetHelper_DriveFaceModelItemHelper_SetIgnoreHoles_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem__System_Boolean_"></a> SetIgnoreHoles\(ComWrapper<ICamApiDriveFaceModelItem\>, bool\)

```csharp
public static void SetIgnoreHoles(this ComWrapper<ICamApiDriveFaceModelItem> itemCom, bool value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiDriveFaceModelItem](CAMAPI.ModelFormerTypes.ICamApiDriveFaceModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_DriveFaceModelItemHelper_SetStepAmount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem__System_Double_"></a> SetStepAmount\(ComWrapper<ICamApiDriveFaceModelItem\>, double\)

```csharp
public static void SetStepAmount(this ComWrapper<ICamApiDriveFaceModelItem> itemCom, double value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiDriveFaceModelItem](CAMAPI.ModelFormerTypes.ICamApiDriveFaceModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_DriveFaceModelItemHelper_SetStepMethod_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem__CAMAPI_ModelFormerTypes_TModelFormerParallelStepMethod_"></a> SetStepMethod\(ComWrapper<ICamApiDriveFaceModelItem\>, TModelFormerParallelStepMethod\)

```csharp
public static void SetStepMethod(this ComWrapper<ICamApiDriveFaceModelItem> itemCom, TModelFormerParallelStepMethod value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiDriveFaceModelItem](CAMAPI.ModelFormerTypes.ICamApiDriveFaceModelItem.md)\>

`value` [TModelFormerParallelStepMethod](CAMAPI.ModelFormerTypes.TModelFormerParallelStepMethod.md)

### <a id="CAMAPI_DotnetHelper_DriveFaceModelItemHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem__System_Double_"></a> SetStock\(ComWrapper<ICamApiDriveFaceModelItem\>, double\)

```csharp
public static void SetStock(this ComWrapper<ICamApiDriveFaceModelItem> itemCom, double value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiDriveFaceModelItem](CAMAPI.ModelFormerTypes.ICamApiDriveFaceModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_DriveFaceModelItemHelper_StepAmount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem__"></a> StepAmount\(ComWrapper<ICamApiDriveFaceModelItem\>\)

```csharp
public static double StepAmount(this ComWrapper<ICamApiDriveFaceModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiDriveFaceModelItem](CAMAPI.ModelFormerTypes.ICamApiDriveFaceModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_DriveFaceModelItemHelper_StepMethod_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem__"></a> StepMethod\(ComWrapper<ICamApiDriveFaceModelItem\>\)

```csharp
public static TModelFormerParallelStepMethod StepMethod(this ComWrapper<ICamApiDriveFaceModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiDriveFaceModelItem](CAMAPI.ModelFormerTypes.ICamApiDriveFaceModelItem.md)\>

#### Returns

 [TModelFormerParallelStepMethod](CAMAPI.ModelFormerTypes.TModelFormerParallelStepMethod.md)

### <a id="CAMAPI_DotnetHelper_DriveFaceModelItemHelper_Stock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiDriveFaceModelItem__"></a> Stock\(ComWrapper<ICamApiDriveFaceModelItem\>\)

```csharp
public static double Stock(this ComWrapper<ICamApiDriveFaceModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiDriveFaceModelItem](CAMAPI.ModelFormerTypes.ICamApiDriveFaceModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

