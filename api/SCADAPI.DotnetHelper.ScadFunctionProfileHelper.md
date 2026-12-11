# <a id="SCADAPI_DotnetHelper_ScadFunctionProfileHelper"></a> Class ScadFunctionProfileHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Operations on a live native sampled function profile.

```csharp
public static class ScadFunctionProfileHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadFunctionProfileHelper](SCADAPI.DotnetHelper.ScadFunctionProfileHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadFunctionProfileHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiFunctionProfile__"></a> GetInfo\(ComWrapper<IScadApiFunctionProfile\>\)

Read parameters; expression trigonometry/polar angles use degrees, rotation uses radians.

```csharp
public static TScadApiFunctionProfileInfo GetInfo(this ComWrapper<IScadApiFunctionProfile> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiFunctionProfile](SCADAPI.Model.IScadApiFunctionProfile.md)\>

#### Returns

 [TScadApiFunctionProfileInfo](SCADAPI.Model.TScadApiFunctionProfileInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadFunctionProfileHelper_GetPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiFunctionProfile__System_Int32_"></a> GetPoint\(ComWrapper<IScadApiFunctionProfile\>, int\)

Read a generated local-XY sample (0..PointCount-1).

```csharp
public static TST2DPoint GetPoint(this ComWrapper<IScadApiFunctionProfile> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiFunctionProfile](SCADAPI.Model.IScadApiFunctionProfile.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

### <a id="SCADAPI_DotnetHelper_ScadFunctionProfileHelper_SetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiFunctionProfile__System_String_System_String_System_Double_System_Double_System_Int32_System_Boolean_System_Double_System_Double_System_Double_"></a> SetGeometry\(ComWrapper<IScadApiFunctionProfile\>, string, string, double, double, int, bool, double, double, double\)

Replace native parameters in one Undo step; Steps counts intervals.

```csharp
public static void SetGeometry(this ComWrapper<IScadApiFunctionProfile> source, string expressionX, string expressionY, double argumentMinimum, double argumentMaximum, int steps, bool polar, double insertX, double insertY, double rotation)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiFunctionProfile](SCADAPI.Model.IScadApiFunctionProfile.md)\>

`expressionX` [string](https://learn.microsoft.com/dotnet/api/system.string)

`expressionY` [string](https://learn.microsoft.com/dotnet/api/system.string)

`argumentMinimum` [double](https://learn.microsoft.com/dotnet/api/system.double)

`argumentMaximum` [double](https://learn.microsoft.com/dotnet/api/system.double)

`steps` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`polar` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`insertX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`insertY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`rotation` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadFunctionProfileHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiFunctionProfile__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadApiFunctionProfile\>, out TResultStatus\)

```csharp
public static TScadApiFunctionProfileInfo TryGetInfo(this ComWrapper<IScadApiFunctionProfile> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiFunctionProfile](SCADAPI.Model.IScadApiFunctionProfile.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiFunctionProfileInfo](SCADAPI.Model.TScadApiFunctionProfileInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadFunctionProfileHelper_TryGetPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiFunctionProfile__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetPoint\(ComWrapper<IScadApiFunctionProfile\>, int, out TResultStatus\)

```csharp
public static TST2DPoint TryGetPoint(this ComWrapper<IScadApiFunctionProfile> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiFunctionProfile](SCADAPI.Model.IScadApiFunctionProfile.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

### <a id="SCADAPI_DotnetHelper_ScadFunctionProfileHelper_TrySetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiFunctionProfile__System_String_System_String_System_Double_System_Double_System_Int32_System_Boolean_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetGeometry\(ComWrapper<IScadApiFunctionProfile\>, string, string, double, double, int, bool, double, double, double, out TResultStatus\)

```csharp
public static void TrySetGeometry(this ComWrapper<IScadApiFunctionProfile> source, string expressionX, string expressionY, double argumentMinimum, double argumentMaximum, int steps, bool polar, double insertX, double insertY, double rotation, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiFunctionProfile](SCADAPI.Model.IScadApiFunctionProfile.md)\>

`expressionX` [string](https://learn.microsoft.com/dotnet/api/system.string)

`expressionY` [string](https://learn.microsoft.com/dotnet/api/system.string)

`argumentMinimum` [double](https://learn.microsoft.com/dotnet/api/system.double)

`argumentMaximum` [double](https://learn.microsoft.com/dotnet/api/system.double)

`steps` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`polar` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`insertX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`insertY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`rotation` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

