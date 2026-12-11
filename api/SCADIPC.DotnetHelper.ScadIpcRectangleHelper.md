# <a id="SCADIPC_DotnetHelper_ScadIpcRectangleHelper"></a> Class ScadIpcRectangleHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcRectangle](SCADIPC.Model.IScadIpcRectangle.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcRectangleHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcRectangleHelper](SCADIPC.DotnetHelper.ScadIpcRectangleHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcRectangleHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRectangle__"></a> GetInfo\(ComWrapper<IScadIpcRectangle\>\)

```csharp
public static TScadApiRectangleInfo GetInfo(this ComWrapper<IScadIpcRectangle> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRectangle](SCADIPC.Model.IScadIpcRectangle.md)\>

#### Returns

 [TScadApiRectangleInfo](SCADAPI.Model.TScadApiRectangleInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRectangleHelper_GetSide_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRectangle__System_Int32_"></a> GetSide\(ComWrapper<IScadIpcRectangle\>, int\)

```csharp
public static ComWrapper<IScadIpcObject> GetSide(this ComWrapper<IScadIpcRectangle> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRectangle](SCADIPC.Model.IScadIpcRectangle.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcRectangleHelper_SetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRectangle__System_Double_System_Double_System_Double_System_Double_System_Double_"></a> SetGeometry\(ComWrapper<IScadIpcRectangle\>, double, double, double, double, double\)

```csharp
public static void SetGeometry(this ComWrapper<IScadIpcRectangle> source, double x, double y, double width, double height, double angle)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRectangle](SCADIPC.Model.IScadIpcRectangle.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`height` [double](https://learn.microsoft.com/dotnet/api/system.double)

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRectangleHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRectangle__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadIpcRectangle\>, out TResultStatus\)

```csharp
public static TScadApiRectangleInfo TryGetInfo(this ComWrapper<IScadIpcRectangle> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRectangle](SCADIPC.Model.IScadIpcRectangle.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiRectangleInfo](SCADAPI.Model.TScadApiRectangleInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRectangleHelper_TryGetSide_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRectangle__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSide\(ComWrapper<IScadIpcRectangle\>, int, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryGetSide(this ComWrapper<IScadIpcRectangle> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRectangle](SCADIPC.Model.IScadIpcRectangle.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcRectangleHelper_TrySetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRectangle__System_Double_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetGeometry\(ComWrapper<IScadIpcRectangle\>, double, double, double, double, double, out TResultStatus\)

```csharp
public static void TrySetGeometry(this ComWrapper<IScadIpcRectangle> source, double x, double y, double width, double height, double angle, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRectangle](SCADIPC.Model.IScadIpcRectangle.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`height` [double](https://learn.microsoft.com/dotnet/api/system.double)

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

