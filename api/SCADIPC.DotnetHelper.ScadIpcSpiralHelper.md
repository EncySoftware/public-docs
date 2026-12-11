# <a id="SCADIPC_DotnetHelper_ScadIpcSpiralHelper"></a> Class ScadIpcSpiralHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcSpiral](SCADIPC.Model.IScadIpcSpiral.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcSpiralHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcSpiralHelper](SCADIPC.DotnetHelper.ScadIpcSpiralHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcSpiralHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpiral__"></a> GetInfo\(ComWrapper<IScadIpcSpiral\>\)

```csharp
public static TScadApiSpiralInfo GetInfo(this ComWrapper<IScadIpcSpiral> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpiral](SCADIPC.Model.IScadIpcSpiral.md)\>

#### Returns

 [TScadApiSpiralInfo](SCADAPI.Model.TScadApiSpiralInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcSpiralHelper_SetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpiral__System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Int32_System_Boolean_System_Double_"></a> SetGeometry\(ComWrapper<IScadIpcSpiral\>, double, double, double, double, double, double, int, bool, double\)

Replace parameters in one native Undo step. No-op and native
            construction refusal preserve Redo. Loops: 1..1000; Deviation: (0,1E7].

```csharp
public static void SetGeometry(this ComWrapper<IScadIpcSpiral> source, double centerX, double centerY, double startX, double startY, double endX, double endY, int loops, bool counterClockwise, double deviation)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpiral](SCADIPC.Model.IScadIpcSpiral.md)\>

`centerX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`endX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`endY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`loops` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`counterClockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`deviation` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcSpiralHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpiral__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadIpcSpiral\>, out TResultStatus\)

```csharp
public static TScadApiSpiralInfo TryGetInfo(this ComWrapper<IScadIpcSpiral> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpiral](SCADIPC.Model.IScadIpcSpiral.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiSpiralInfo](SCADAPI.Model.TScadApiSpiralInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcSpiralHelper_TrySetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpiral__System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Int32_System_Boolean_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetGeometry\(ComWrapper<IScadIpcSpiral\>, double, double, double, double, double, double, int, bool, double, out TResultStatus\)

```csharp
public static void TrySetGeometry(this ComWrapper<IScadIpcSpiral> source, double centerX, double centerY, double startX, double startY, double endX, double endY, int loops, bool counterClockwise, double deviation, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpiral](SCADIPC.Model.IScadIpcSpiral.md)\>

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

