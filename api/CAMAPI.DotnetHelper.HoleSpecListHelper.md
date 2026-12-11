# <a id="CAMAPI_DotnetHelper_HoleSpecListHelper"></a> Class HoleSpecListHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiHoleSpecList](CAMAPI.ModelFormerTypes.ICamApiHoleSpecList.md) — an accumulator of hole specifications
passed to [AddHolesBatch(ICamApiHoleSpecList)](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithHoles.md#CAMAPI_ModelFormerTypes_ICamApiModelFormerWithHoles_AddHolesBatch_CAMAPI_ModelFormerTypes_ICamApiHoleSpecList_).

```csharp
public static class HoleSpecListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[HoleSpecListHelper](CAMAPI.DotnetHelper.HoleSpecListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_HoleSpecListHelper_AddAngular_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleSpecList__System_Double_System_Double_System_Int32_System_Int32_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_"></a> AddAngular\(ComWrapper<ICamApiHoleSpecList\>, double, double, int, int, double, double, double, double, double, double\)

Rectangular grid with staggered odd rows (oddRowOffsetX/Y), rotated by angle (radians).

```csharp
public static void AddAngular(this ComWrapper<ICamApiHoleSpecList> com, double startX, double startY, int rows, int cols, double stepX, double stepY, double oddRowOffsetX, double oddRowOffsetY, double angle, double diameter)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleSpecList](CAMAPI.ModelFormerTypes.ICamApiHoleSpecList.md)\>

`startX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`rows` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`cols` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`stepX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`stepY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`oddRowOffsetX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`oddRowOffsetY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`diameter` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_HoleSpecListHelper_AddCircular_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleSpecList__System_Double_System_Double_System_Int32_System_Double_System_Double_System_Double_System_Double_"></a> AddCircular\(ComWrapper<ICamApiHoleSpecList\>, double, double, int, double, double, double, double\)

Evenly distributed holes on a circle: count holes, first at startAngle, step angleStep (radians).

```csharp
public static void AddCircular(this ComWrapper<ICamApiHoleSpecList> com, double centerX, double centerY, int count, double radius, double startAngle, double angleStep, double diameter)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleSpecList](CAMAPI.ModelFormerTypes.ICamApiHoleSpecList.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`count` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`angleStep` [double](https://learn.microsoft.com/dotnet/api/system.double)

`diameter` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_HoleSpecListHelper_AddConcentric_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleSpecList__System_Double_System_Double_System_Int32_System_Int32_System_Double_System_Double_System_Double_System_Double_System_Double_"></a> AddConcentric\(ComWrapper<ICamApiHoleSpecList\>, double, double, int, int, double, double, double, double, double\)

K concentric circles (circles), holesPerCircle holes each; step distance between circles.

```csharp
public static void AddConcentric(this ComWrapper<ICamApiHoleSpecList> com, double centerX, double centerY, int holesPerCircle, int circles, double startRadius, double distance, double startAngle, double angleStep, double diameter)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleSpecList](CAMAPI.ModelFormerTypes.ICamApiHoleSpecList.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`holesPerCircle` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`circles` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`startRadius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`distance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`angleStep` [double](https://learn.microsoft.com/dotnet/api/system.double)

`diameter` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_HoleSpecListHelper_AddLinear_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleSpecList__System_Double_System_Double_System_Int32_System_Int32_System_Double_System_Double_System_Double_System_Double_"></a> AddLinear\(ComWrapper<ICamApiHoleSpecList\>, double, double, int, int, double, double, double, double\)

Rectangular grid rows × cols, step (stepX, stepY), rotated by angle (radians).

```csharp
public static void AddLinear(this ComWrapper<ICamApiHoleSpecList> com, double startX, double startY, int rows, int cols, double stepX, double stepY, double angle, double diameter)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleSpecList](CAMAPI.ModelFormerTypes.ICamApiHoleSpecList.md)\>

`startX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`rows` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`cols` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`stepX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`stepY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`diameter` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_HoleSpecListHelper_AddOne_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleSpecList__STTypes_TST3DMatrix_System_Double_"></a> AddOne\(ComWrapper<ICamApiHoleSpecList\>, TST3DMatrix, double\)

Append a single hole with an explicit LCS (overrides list-level LCS for this entry).

```csharp
public static void AddOne(this ComWrapper<ICamApiHoleSpecList> com, TST3DMatrix holeLCS, double diameter)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleSpecList](CAMAPI.ModelFormerTypes.ICamApiHoleSpecList.md)\>

`holeLCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

`diameter` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_HoleSpecListHelper_AddParallelogram_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleSpecList__System_Double_System_Double_System_Int32_System_Int32_System_Double_System_Double_System_Double_System_Double_CAMAPI_ModelFormerTypes_THolePatternParallelogramStepMode_System_Double_"></a> AddParallelogram\(ComWrapper<ICamApiHoleSpecList\>, double, double, int, int, double, double, double, double, THolePatternParallelogramStepMode, double\)

Parallelogram grid with two axes (angle1, angle2 in radians); stepMode selects absolute/increment.

```csharp
public static void AddParallelogram(this ComWrapper<ICamApiHoleSpecList> com, double startX, double startY, int rows, int cols, double stepX, double stepY, double angle1, double angle2, THolePatternParallelogramStepMode stepMode, double diameter)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleSpecList](CAMAPI.ModelFormerTypes.ICamApiHoleSpecList.md)\>

`startX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`rows` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`cols` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`stepX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`stepY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`angle1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`angle2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`stepMode` [THolePatternParallelogramStepMode](CAMAPI.ModelFormerTypes.THolePatternParallelogramStepMode.md)

`diameter` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_HoleSpecListHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleSpecList__"></a> Clear\(ComWrapper<ICamApiHoleSpecList\>\)

Remove all accumulated hole specs; does not reset LCS/Level settings.

```csharp
public static void Clear(this ComWrapper<ICamApiHoleSpecList> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleSpecList](CAMAPI.ModelFormerTypes.ICamApiHoleSpecList.md)\>

### <a id="CAMAPI_DotnetHelper_HoleSpecListHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleSpecList__"></a> Count\(ComWrapper<ICamApiHoleSpecList\>\)

Count of hole specifications accumulated in the list.

```csharp
public static int Count(this ComWrapper<ICamApiHoleSpecList> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleSpecList](CAMAPI.ModelFormerTypes.ICamApiHoleSpecList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_HoleSpecListHelper_SetBottomLevel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleSpecList__System_Double_"></a> SetBottomLevel\(ComWrapper<ICamApiHoleSpecList\>, double\)

Bottom-level value applied to every hole when `CAMAPI.ModelFormerTypes.THoleBottomLevelMode.hblmManual`.

```csharp
public static void SetBottomLevel(this ComWrapper<ICamApiHoleSpecList> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleSpecList](CAMAPI.ModelFormerTypes.ICamApiHoleSpecList.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_HoleSpecListHelper_SetBottomLevelMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleSpecList__CAMAPI_ModelFormerTypes_THoleBottomLevelMode_"></a> SetBottomLevelMode\(ComWrapper<ICamApiHoleSpecList\>, THoleBottomLevelMode\)

```csharp
public static void SetBottomLevelMode(this ComWrapper<ICamApiHoleSpecList> com, THoleBottomLevelMode mode)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleSpecList](CAMAPI.ModelFormerTypes.ICamApiHoleSpecList.md)\>

`mode` [THoleBottomLevelMode](CAMAPI.ModelFormerTypes.THoleBottomLevelMode.md)

### <a id="CAMAPI_DotnetHelper_HoleSpecListHelper_SetLCS_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleSpecList__STTypes_TST3DMatrix_"></a> SetLCS\(ComWrapper<ICamApiHoleSpecList\>, TST3DMatrix\)

Local coordinate system shared by all holes added via pattern methods.

```csharp
public static void SetLCS(this ComWrapper<ICamApiHoleSpecList> com, TST3DMatrix lcs)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleSpecList](CAMAPI.ModelFormerTypes.ICamApiHoleSpecList.md)\>

`lcs` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_HoleSpecListHelper_SetTopLevel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleSpecList__System_Double_"></a> SetTopLevel\(ComWrapper<ICamApiHoleSpecList\>, double\)

Top-level value applied to every hole when `CAMAPI.ModelFormerTypes.THoleTopLevelMode.htlmManual`.

```csharp
public static void SetTopLevel(this ComWrapper<ICamApiHoleSpecList> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleSpecList](CAMAPI.ModelFormerTypes.ICamApiHoleSpecList.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_HoleSpecListHelper_SetTopLevelMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleSpecList__CAMAPI_ModelFormerTypes_THoleTopLevelMode_"></a> SetTopLevelMode\(ComWrapper<ICamApiHoleSpecList\>, THoleTopLevelMode\)

```csharp
public static void SetTopLevelMode(this ComWrapper<ICamApiHoleSpecList> com, THoleTopLevelMode mode)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleSpecList](CAMAPI.ModelFormerTypes.ICamApiHoleSpecList.md)\>

`mode` [THoleTopLevelMode](CAMAPI.ModelFormerTypes.THoleTopLevelMode.md)

