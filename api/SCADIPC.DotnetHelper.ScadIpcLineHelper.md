# <a id="SCADIPC_DotnetHelper_ScadIpcLineHelper"></a> Class ScadIpcLineHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcLine](SCADIPC.Model.IScadIpcLine.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcLineHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcLineHelper](SCADIPC.DotnetHelper.ScadIpcLineHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcLineHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLine__"></a> GetInfo\(ComWrapper<IScadIpcLine\>\)

```csharp
public static TScadApiLineInfo GetInfo(this ComWrapper<IScadIpcLine> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLine](SCADIPC.Model.IScadIpcLine.md)\>

#### Returns

 [TScadApiLineInfo](SCADAPI.Model.TScadApiLineInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLineHelper_SetEndpoints_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLine__System_Double_System_Double_System_Double_System_Double_"></a> SetEndpoints\(ComWrapper<IScadIpcLine\>, double, double, double, double\)

Change both endpoints in one Undo step. Every native link of the line (dimensions, constraints, dependents) follows the edit in the same step, as an edit in the editor; selection is rejected.

```csharp
public static void SetEndpoints(this ComWrapper<IScadIpcLine> source, double x1, double y1, double x2, double y2)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLine](SCADIPC.Model.IScadIpcLine.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLineHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLine__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadIpcLine\>, out TResultStatus\)

```csharp
public static TScadApiLineInfo TryGetInfo(this ComWrapper<IScadIpcLine> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLine](SCADIPC.Model.IScadIpcLine.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiLineInfo](SCADAPI.Model.TScadApiLineInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLineHelper_TrySetEndpoints_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLine__System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetEndpoints\(ComWrapper<IScadIpcLine\>, double, double, double, double, out TResultStatus\)

```csharp
public static void TrySetEndpoints(this ComWrapper<IScadIpcLine> source, double x1, double y1, double x2, double y2, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLine](SCADIPC.Model.IScadIpcLine.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

