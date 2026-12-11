# <a id="SCADAPI_DotnetHelper_ScadSpiralHelper"></a> Class ScadSpiralHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Operations on a live native Archimedean spiral.

```csharp
public static class ScadSpiralHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadSpiralHelper](SCADAPI.DotnetHelper.ScadSpiralHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadSpiralHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpiral__"></a> GetInfo\(ComWrapper<IScadApiSpiral\>\)

```csharp
public static TScadApiSpiralInfo GetInfo(this ComWrapper<IScadApiSpiral> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpiral](SCADAPI.Model.IScadApiSpiral.md)\>

#### Returns

 [TScadApiSpiralInfo](SCADAPI.Model.TScadApiSpiralInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadSpiralHelper_SetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpiral__System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Int32_System_Boolean_System_Double_"></a> SetGeometry\(ComWrapper<IScadApiSpiral\>, double, double, double, double, double, double, int, bool, double\)

Replace native parameters in one Undo step, in plane-local XY.

```csharp
public static void SetGeometry(this ComWrapper<IScadApiSpiral> source, double centerX, double centerY, double startX, double startY, double endX, double endY, int loops, bool counterClockwise, double deviation)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpiral](SCADAPI.Model.IScadApiSpiral.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`endX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`endY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`loops` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`counterClockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`deviation` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSpiralHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpiral__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadApiSpiral\>, out TResultStatus\)

```csharp
public static TScadApiSpiralInfo TryGetInfo(this ComWrapper<IScadApiSpiral> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpiral](SCADAPI.Model.IScadApiSpiral.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiSpiralInfo](SCADAPI.Model.TScadApiSpiralInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadSpiralHelper_TrySetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpiral__System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Int32_System_Boolean_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetGeometry\(ComWrapper<IScadApiSpiral\>, double, double, double, double, double, double, int, bool, double, out TResultStatus\)

```csharp
public static void TrySetGeometry(this ComWrapper<IScadApiSpiral> source, double centerX, double centerY, double startX, double startY, double endX, double endY, int loops, bool counterClockwise, double deviation, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpiral](SCADAPI.Model.IScadApiSpiral.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`endX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`endY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`loops` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`counterClockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`deviation` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

