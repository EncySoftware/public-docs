# <a id="SCADIPC_DotnetHelper_ScadIpcChamferHelper"></a> Class ScadIpcChamferHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcChamfer](SCADIPC.Model.IScadIpcChamfer.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcChamferHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcChamferHelper](SCADIPC.DotnetHelper.ScadIpcChamferHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcChamferHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcChamfer__"></a> GetInfo\(ComWrapper<IScadIpcChamfer\>\)

Read the current geometry and base object IDs.

```csharp
public static TScadApiCornerInfo GetInfo(this ComWrapper<IScadIpcChamfer> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcChamfer](SCADIPC.Model.IScadIpcChamfer.md)\>

#### Returns

 [TScadApiCornerInfo](SCADAPI.Model.TScadApiCornerInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcChamferHelper_SetSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcChamfer__System_Double_"></a> SetSize\(ComWrapper<IScadIpcChamfer\>, double\)

Change the existing chamfer distance in model
            units through native inspector calculations, in one Undo step. Requires
            two independent line/arc bases without external constraints/dependents.
            Size must be finite and in (1e-7, 1e12]. An unchanged size preserves Redo.
            Does not accept Deferred export or publish to CAM.

```csharp
public static void SetSize(this ComWrapper<IScadIpcChamfer> source, double size)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcChamfer](SCADIPC.Model.IScadIpcChamfer.md)\>

`size` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcChamferHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcChamfer__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadIpcChamfer\>, out TResultStatus\)

```csharp
public static TScadApiCornerInfo TryGetInfo(this ComWrapper<IScadIpcChamfer> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcChamfer](SCADIPC.Model.IScadIpcChamfer.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiCornerInfo](SCADAPI.Model.TScadApiCornerInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcChamferHelper_TrySetSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcChamfer__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetSize\(ComWrapper<IScadIpcChamfer\>, double, out TResultStatus\)

```csharp
public static void TrySetSize(this ComWrapper<IScadIpcChamfer> source, double size, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcChamfer](SCADIPC.Model.IScadIpcChamfer.md)\>

`size` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

