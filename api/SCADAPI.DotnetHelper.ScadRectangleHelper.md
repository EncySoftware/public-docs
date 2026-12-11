# <a id="SCADAPI_DotnetHelper_ScadRectangleHelper"></a> Class ScadRectangleHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

In-process SCAD API. Call on the application main thread and dispose returned wrappers.

```csharp
public static class ScadRectangleHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadRectangleHelper](SCADAPI.DotnetHelper.ScadRectangleHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadRectangleHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRectangle__"></a> GetInfo\(ComWrapper<IScadApiRectangle\>\)

```csharp
public static TScadApiRectangleInfo GetInfo(this ComWrapper<IScadApiRectangle> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRectangle](SCADAPI.Model.IScadApiRectangle.md)\>

#### Returns

 [TScadApiRectangleInfo](SCADAPI.Model.TScadApiRectangleInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadRectangleHelper_GetSide_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRectangle__System_Int32_"></a> GetSide\(ComWrapper<IScadApiRectangle\>, int\)

```csharp
public static ComWrapper<IScadApiObject> GetSide(this ComWrapper<IScadApiRectangle> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRectangle](SCADAPI.Model.IScadApiRectangle.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadRectangleHelper_SetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRectangle__System_Double_System_Double_System_Double_System_Double_System_Double_"></a> SetGeometry\(ComWrapper<IScadApiRectangle\>, double, double, double, double, double\)

```csharp
public static void SetGeometry(this ComWrapper<IScadApiRectangle> source, double x, double y, double width, double height, double angle)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRectangle](SCADAPI.Model.IScadApiRectangle.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`height` [double](https://learn.microsoft.com/dotnet/api/system.double)

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadRectangleHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRectangle__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadApiRectangle\>, out TResultStatus\)

```csharp
public static TScadApiRectangleInfo TryGetInfo(this ComWrapper<IScadApiRectangle> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRectangle](SCADAPI.Model.IScadApiRectangle.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiRectangleInfo](SCADAPI.Model.TScadApiRectangleInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadRectangleHelper_TryGetSide_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRectangle__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSide\(ComWrapper<IScadApiRectangle\>, int, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiObject> TryGetSide(this ComWrapper<IScadApiRectangle> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRectangle](SCADAPI.Model.IScadApiRectangle.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadRectangleHelper_TrySetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRectangle__System_Double_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetGeometry\(ComWrapper<IScadApiRectangle\>, double, double, double, double, double, out TResultStatus\)

```csharp
public static void TrySetGeometry(this ComWrapper<IScadApiRectangle> source, double x, double y, double width, double height, double angle, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRectangle](SCADAPI.Model.IScadApiRectangle.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`height` [double](https://learn.microsoft.com/dotnet/api/system.double)

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

