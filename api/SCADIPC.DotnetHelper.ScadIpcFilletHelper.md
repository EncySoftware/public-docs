# <a id="SCADIPC_DotnetHelper_ScadIpcFilletHelper"></a> Class ScadIpcFilletHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcFillet](SCADIPC.Model.IScadIpcFillet.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcFilletHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcFilletHelper](SCADIPC.DotnetHelper.ScadIpcFilletHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcFilletHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcFillet__"></a> GetInfo\(ComWrapper<IScadIpcFillet\>\)

Read the current geometry and base object IDs.

```csharp
public static TScadApiCornerInfo GetInfo(this ComWrapper<IScadIpcFillet> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcFillet](SCADIPC.Model.IScadIpcFillet.md)\>

#### Returns

 [TScadApiCornerInfo](SCADAPI.Model.TScadApiCornerInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcFilletHelper_SetSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcFillet__System_Double_"></a> SetSize\(ComWrapper<IScadIpcFillet\>, double\)

Change the existing fillet radius in model
            units through native inspector calculations, in one Undo step. Requires
            two independent line/arc bases without external constraints/dependents.
            Size must be finite and in (1e-7, 1e12]. An unchanged size preserves Redo.
            Does not accept Deferred export or publish to CAM.

```csharp
public static void SetSize(this ComWrapper<IScadIpcFillet> source, double size)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcFillet](SCADIPC.Model.IScadIpcFillet.md)\>

`size` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcFilletHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcFillet__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadIpcFillet\>, out TResultStatus\)

```csharp
public static TScadApiCornerInfo TryGetInfo(this ComWrapper<IScadIpcFillet> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcFillet](SCADIPC.Model.IScadIpcFillet.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiCornerInfo](SCADAPI.Model.TScadApiCornerInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcFilletHelper_TrySetSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcFillet__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetSize\(ComWrapper<IScadIpcFillet\>, double, out TResultStatus\)

```csharp
public static void TrySetSize(this ComWrapper<IScadIpcFillet> source, double size, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcFillet](SCADIPC.Model.IScadIpcFillet.md)\>

`size` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

