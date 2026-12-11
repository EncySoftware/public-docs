# <a id="SCADIPC_DotnetHelper_ScadIpcFunctionProfileHelper"></a> Class ScadIpcFunctionProfileHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcFunctionProfile](SCADIPC.Model.IScadIpcFunctionProfile.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcFunctionProfileHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcFunctionProfileHelper](SCADIPC.DotnetHelper.ScadIpcFunctionProfileHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcFunctionProfileHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcFunctionProfile__"></a> GetInfo\(ComWrapper<IScadIpcFunctionProfile\>\)

Read requested parameters and generated point count.

```csharp
public static TScadApiFunctionProfileInfo GetInfo(this ComWrapper<IScadIpcFunctionProfile> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcFunctionProfile](SCADIPC.Model.IScadIpcFunctionProfile.md)\>

#### Returns

 [TScadApiFunctionProfileInfo](SCADAPI.Model.TScadApiFunctionProfileInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcFunctionProfileHelper_GetPoint_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcFunctionProfile__System_Int32_"></a> GetPoint\(ComWrapper<IScadIpcFunctionProfile\>, int\)

Read a generated sample in plane-local XY, in model units; index 0..PointCount-1.
            Samples are copied values, not independently editable objects.

```csharp
public static TST2DPoint GetPoint(this ComWrapper<IScadIpcFunctionProfile> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcFunctionProfile](SCADIPC.Model.IScadIpcFunctionProfile.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcFunctionProfileHelper_SetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcFunctionProfile__System_String_System_String_System_Double_System_Double_System_Int32_System_Boolean_System_Double_System_Double_System_Double_"></a> SetGeometry\(ComWrapper<IScadIpcFunctionProfile\>, string, string, double, double, int, bool, double, double, double\)

Replace geometry in one native Undo step. Expressions: 1..4096
            characters, Steps: 1..10000, distinct ArgumentMinimum and ArgumentMaximum. Invalid samples and
            construction refusal are rejected before history. Exact no-op preserves Redo.

```csharp
public static void SetGeometry(this ComWrapper<IScadIpcFunctionProfile> source, string expressionX, string expressionY, double argumentMinimum, double argumentMaximum, int steps, bool polar, double insertX, double insertY, double rotation)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcFunctionProfile](SCADIPC.Model.IScadIpcFunctionProfile.md)\>

`expressionX` [string](https://learn.microsoft.com/dotnet/api/system.string)

`expressionY` [string](https://learn.microsoft.com/dotnet/api/system.string)

`argumentMinimum` [double](https://learn.microsoft.com/dotnet/api/system.double)

`argumentMaximum` [double](https://learn.microsoft.com/dotnet/api/system.double)

`steps` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`polar` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`insertX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`insertY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`rotation` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcFunctionProfileHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcFunctionProfile__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadIpcFunctionProfile\>, out TResultStatus\)

```csharp
public static TScadApiFunctionProfileInfo TryGetInfo(this ComWrapper<IScadIpcFunctionProfile> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcFunctionProfile](SCADIPC.Model.IScadIpcFunctionProfile.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiFunctionProfileInfo](SCADAPI.Model.TScadApiFunctionProfileInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcFunctionProfileHelper_TryGetPoint_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcFunctionProfile__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetPoint\(ComWrapper<IScadIpcFunctionProfile\>, int, out TResultStatus\)

```csharp
public static TST2DPoint TryGetPoint(this ComWrapper<IScadIpcFunctionProfile> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcFunctionProfile](SCADIPC.Model.IScadIpcFunctionProfile.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcFunctionProfileHelper_TrySetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcFunctionProfile__System_String_System_String_System_Double_System_Double_System_Int32_System_Boolean_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetGeometry\(ComWrapper<IScadIpcFunctionProfile\>, string, string, double, double, int, bool, double, double, double, out TResultStatus\)

```csharp
public static void TrySetGeometry(this ComWrapper<IScadIpcFunctionProfile> source, string expressionX, string expressionY, double argumentMinimum, double argumentMaximum, int steps, bool polar, double insertX, double insertY, double rotation, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcFunctionProfile](SCADIPC.Model.IScadIpcFunctionProfile.md)\>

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

