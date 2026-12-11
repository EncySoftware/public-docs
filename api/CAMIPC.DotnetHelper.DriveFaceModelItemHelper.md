# <a id="CAMIPC_DotnetHelper_DriveFaceModelItemHelper"></a> Class DriveFaceModelItemHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcDriveFaceModelItem](CAMIPC.ModelFormerTypes.ICamIpcDriveFaceModelItem.md)

```csharp
public static class DriveFaceModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DriveFaceModelItemHelper](CAMIPC.DotnetHelper.DriveFaceModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_DriveFaceModelItemHelper_AddFace_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem__System_String_"></a> AddFace\(ComWrapper<ICamIpcDriveFaceModelItem\>, string\)

```csharp
public static void AddFace(this ComWrapper<ICamIpcDriveFaceModelItem> itemCom, string faceFullName)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcDriveFaceModelItem](CAMIPC.ModelFormerTypes.ICamIpcDriveFaceModelItem.md)\>

`faceFullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_DriveFaceModelItemHelper_AlternateFrontSide_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem__"></a> AlternateFrontSide\(ComWrapper<ICamIpcDriveFaceModelItem\>\)

Flip the positive side of the faces

```csharp
public static bool AlternateFrontSide(this ComWrapper<ICamIpcDriveFaceModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcDriveFaceModelItem](CAMIPC.ModelFormerTypes.ICamIpcDriveFaceModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_DriveFaceModelItemHelper_AlternateStreamlines_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem__"></a> AlternateStreamlines\(ComWrapper<ICamIpcDriveFaceModelItem\>\)

Flip the direction of the streamlines

```csharp
public static bool AlternateStreamlines(this ComWrapper<ICamIpcDriveFaceModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcDriveFaceModelItem](CAMIPC.ModelFormerTypes.ICamIpcDriveFaceModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_DriveFaceModelItemHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem__"></a> Clear\(ComWrapper<ICamIpcDriveFaceModelItem\>\)

```csharp
public static void Clear(this ComWrapper<ICamIpcDriveFaceModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcDriveFaceModelItem](CAMIPC.ModelFormerTypes.ICamIpcDriveFaceModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_DriveFaceModelItemHelper_CurvesDistribution_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem__"></a> CurvesDistribution\(ComWrapper<ICamIpcDriveFaceModelItem\>\)

Curve distribution (start point selection strategy)

```csharp
public static TModelFormerCurveDistribution CurvesDistribution(this ComWrapper<ICamIpcDriveFaceModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcDriveFaceModelItem](CAMIPC.ModelFormerTypes.ICamIpcDriveFaceModelItem.md)\>

#### Returns

 [TModelFormerCurveDistribution](CAMIPC.ModelFormerTypes.TModelFormerCurveDistribution.md)

### <a id="CAMIPC_DotnetHelper_DriveFaceModelItemHelper_DeleteFace_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem__System_Int32_"></a> DeleteFace\(ComWrapper<ICamIpcDriveFaceModelItem\>, int\)

```csharp
public static void DeleteFace(this ComWrapper<ICamIpcDriveFaceModelItem> itemCom, int index)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcDriveFaceModelItem](CAMIPC.ModelFormerTypes.ICamIpcDriveFaceModelItem.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_DriveFaceModelItemHelper_FacesCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem__"></a> FacesCount\(ComWrapper<ICamIpcDriveFaceModelItem\>\)

```csharp
public static int FacesCount(this ComWrapper<ICamIpcDriveFaceModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcDriveFaceModelItem](CAMIPC.ModelFormerTypes.ICamIpcDriveFaceModelItem.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_DriveFaceModelItemHelper_IgnoreHoles_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem__"></a> IgnoreHoles\(ComWrapper<ICamIpcDriveFaceModelItem\>\)

Whether to ignore holes when building streamlines

```csharp
public static bool IgnoreHoles(this ComWrapper<ICamIpcDriveFaceModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcDriveFaceModelItem](CAMIPC.ModelFormerTypes.ICamIpcDriveFaceModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_DriveFaceModelItemHelper_SetAlternateFrontSide_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem__System_Boolean_"></a> SetAlternateFrontSide\(ComWrapper<ICamIpcDriveFaceModelItem\>, bool\)

Set whether to flip the positive side of the faces

```csharp
public static void SetAlternateFrontSide(this ComWrapper<ICamIpcDriveFaceModelItem> itemCom, bool value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcDriveFaceModelItem](CAMIPC.ModelFormerTypes.ICamIpcDriveFaceModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_DriveFaceModelItemHelper_SetAlternateStreamlines_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem__System_Boolean_"></a> SetAlternateStreamlines\(ComWrapper<ICamIpcDriveFaceModelItem\>, bool\)

Set whether to flip the direction of the streamlines

```csharp
public static void SetAlternateStreamlines(this ComWrapper<ICamIpcDriveFaceModelItem> itemCom, bool value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcDriveFaceModelItem](CAMIPC.ModelFormerTypes.ICamIpcDriveFaceModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_DriveFaceModelItemHelper_SetCurvesDistribution_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem__CAMIPC_ModelFormerTypes_TModelFormerCurveDistribution_"></a> SetCurvesDistribution\(ComWrapper<ICamIpcDriveFaceModelItem\>, TModelFormerCurveDistribution\)

Set curve distribution (start point selection strategy)

```csharp
public static void SetCurvesDistribution(this ComWrapper<ICamIpcDriveFaceModelItem> itemCom, TModelFormerCurveDistribution value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcDriveFaceModelItem](CAMIPC.ModelFormerTypes.ICamIpcDriveFaceModelItem.md)\>

`value` [TModelFormerCurveDistribution](CAMIPC.ModelFormerTypes.TModelFormerCurveDistribution.md)

### <a id="CAMIPC_DotnetHelper_DriveFaceModelItemHelper_SetIgnoreHoles_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem__System_Boolean_"></a> SetIgnoreHoles\(ComWrapper<ICamIpcDriveFaceModelItem\>, bool\)

Set whether to ignore holes when building streamlines

```csharp
public static void SetIgnoreHoles(this ComWrapper<ICamIpcDriveFaceModelItem> itemCom, bool value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcDriveFaceModelItem](CAMIPC.ModelFormerTypes.ICamIpcDriveFaceModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_DriveFaceModelItemHelper_SetStepAmount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem__System_Double_"></a> SetStepAmount\(ComWrapper<ICamIpcDriveFaceModelItem\>, double\)

Set step amount between parallel passes

```csharp
public static void SetStepAmount(this ComWrapper<ICamIpcDriveFaceModelItem> itemCom, double value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcDriveFaceModelItem](CAMIPC.ModelFormerTypes.ICamIpcDriveFaceModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_DriveFaceModelItemHelper_SetStepMethod_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem__CAMIPC_ModelFormerTypes_TModelFormerParallelStepMethod_"></a> SetStepMethod\(ComWrapper<ICamIpcDriveFaceModelItem\>, TModelFormerParallelStepMethod\)

Set method used to calculate the step between parallel passes

```csharp
public static void SetStepMethod(this ComWrapper<ICamIpcDriveFaceModelItem> itemCom, TModelFormerParallelStepMethod value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcDriveFaceModelItem](CAMIPC.ModelFormerTypes.ICamIpcDriveFaceModelItem.md)\>

`value` [TModelFormerParallelStepMethod](CAMIPC.ModelFormerTypes.TModelFormerParallelStepMethod.md)

### <a id="CAMIPC_DotnetHelper_DriveFaceModelItemHelper_StepAmount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem__"></a> StepAmount\(ComWrapper<ICamIpcDriveFaceModelItem\>\)

Step amount between parallel passes

```csharp
public static double StepAmount(this ComWrapper<ICamIpcDriveFaceModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcDriveFaceModelItem](CAMIPC.ModelFormerTypes.ICamIpcDriveFaceModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_DriveFaceModelItemHelper_StepMethod_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcDriveFaceModelItem__"></a> StepMethod\(ComWrapper<ICamIpcDriveFaceModelItem\>\)

Method used to calculate the step between parallel passes

```csharp
public static TModelFormerParallelStepMethod StepMethod(this ComWrapper<ICamIpcDriveFaceModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcDriveFaceModelItem](CAMIPC.ModelFormerTypes.ICamIpcDriveFaceModelItem.md)\>

#### Returns

 [TModelFormerParallelStepMethod](CAMIPC.ModelFormerTypes.TModelFormerParallelStepMethod.md)

