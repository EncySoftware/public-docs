# <a id="SCADIPC_DotnetHelper_ScadIpcPointHelper"></a> Class ScadIpcPointHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcPoint](SCADIPC.Model.IScadIpcPoint.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcPointHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcPointHelper](SCADIPC.DotnetHelper.ScadIpcPointHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcPointHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPoint__"></a> GetInfo\(ComWrapper<IScadIpcPoint\>\)

Read current geometry in plane-local coordinates.

```csharp
public static TScadApiPointInfo GetInfo(this ComWrapper<IScadIpcPoint> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPoint](SCADIPC.Model.IScadIpcPoint.md)\>

#### Returns

 [TScadApiPointInfo](SCADAPI.Model.TScadApiPointInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcPointHelper_SetPosition_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPoint__System_Double_System_Double_"></a> SetPosition\(ComWrapper<IScadIpcPoint\>, double, double\)

Change geometry in one Undo step. Requires an independent object with no selection on its plane. Every native link of the point follows the edit in the same step, as an edit in the editor.

```csharp
public static void SetPosition(this ComWrapper<IScadIpcPoint> source, double x, double y)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPoint](SCADIPC.Model.IScadIpcPoint.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcPointHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPoint__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadIpcPoint\>, out TResultStatus\)

```csharp
public static TScadApiPointInfo TryGetInfo(this ComWrapper<IScadIpcPoint> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPoint](SCADIPC.Model.IScadIpcPoint.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiPointInfo](SCADAPI.Model.TScadApiPointInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcPointHelper_TrySetPosition_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcPoint__System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetPosition\(ComWrapper<IScadIpcPoint\>, double, double, out TResultStatus\)

```csharp
public static void TrySetPosition(this ComWrapper<IScadIpcPoint> source, double x, double y, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPoint](SCADIPC.Model.IScadIpcPoint.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

