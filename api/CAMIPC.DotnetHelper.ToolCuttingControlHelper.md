# <a id="CAMIPC_DotnetHelper_ToolCuttingControlHelper"></a> Class ToolCuttingControlHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcToolCuttingControl](CAMIPC.ToolCutting.ICamIpcToolCuttingControl.md) — the feeds and speeds calculator of CAM

```csharp
public static class ToolCuttingControlHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ToolCuttingControlHelper](CAMIPC.DotnetHelper.ToolCuttingControlHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ToolCuttingControlHelper_GetToolCuttingControl_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> GetToolCuttingControl\(ComWrapper<ICamIpcApplication\>\)

Return the feeds and speeds calculator, the singleton extension Extension.Helper.ToolCutting

```csharp
public static ComWrapper<ICamIpcToolCuttingControl> GetToolCuttingControl(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolCuttingControl](CAMIPC.ToolCutting.ICamIpcToolCuttingControl.md)\>

### <a id="CAMIPC_DotnetHelper_ToolCuttingControlHelper_ToolCuttingLibLocalServer_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolCutting_ICamIpcToolCuttingControl__"></a> ToolCuttingLibLocalServer\(ComWrapper<ICamIpcToolCuttingControl\>\)

Library of the calculator with the active library of the user; the calculation without the window is its
GetMillFeedSpeed

```csharp
public static ComWrapper<ICamIpcToolCuttingLibLocalServer> ToolCuttingLibLocalServer(this ComWrapper<ICamIpcToolCuttingControl> controlCom)
```

#### Parameters

`controlCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolCuttingControl](CAMIPC.ToolCutting.ICamIpcToolCuttingControl.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolCuttingLibLocalServer](CAMIPC.ToolCutting.ICamIpcToolCuttingLibLocalServer.md)\>

