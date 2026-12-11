# <a id="CAMAPI_DotnetHelper_ToolCuttingControlHelper"></a> Class ToolCuttingControlHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICAMAPI\_ToolCuttingControl](CAMAPI.CuttingControlInt.ICAMAPI_ToolCuttingControl.md) — the feeds and speeds calculator of CAM

```csharp
public static class ToolCuttingControlHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ToolCuttingControlHelper](CAMAPI.DotnetHelper.ToolCuttingControlHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ToolCuttingControlHelper_CreateToolCuttingForm_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingControl__System_String_System_Double_System_Double_CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialogOnApply_"></a> CreateToolCuttingForm\(ComWrapper<ICAMAPI\_ToolCuttingControl\>, string, double, double, ICAMAPI\_ToolCuttingDialogOnApply\)

Create the calculator window for a tool; <code class="paramref">onApply</code> receives the values the user applies.
Show it with ShowForm or ShowFormNonModal; a window that was never shown is freed with the returned wrapper

```csharp
public static ComWrapper<ICAMAPI_ToolCuttingDialog> CreateToolCuttingForm(this ComWrapper<ICAMAPI_ToolCuttingControl> controlCom, string toolName, double toolDiameter, double toolLength, ICAMAPI_ToolCuttingDialogOnApply onApply)
```

#### Parameters

`controlCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPI\_ToolCuttingControl](CAMAPI.CuttingControlInt.ICAMAPI_ToolCuttingControl.md)\>

`toolName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`toolDiameter` [double](https://learn.microsoft.com/dotnet/api/system.double)

`toolLength` [double](https://learn.microsoft.com/dotnet/api/system.double)

`onApply` [ICAMAPI\_ToolCuttingDialogOnApply](CAMAPI.CuttingControlInt.ICAMAPI_ToolCuttingDialogOnApply.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPI\_ToolCuttingDialog](CAMAPI.CuttingControlInt.ICAMAPI_ToolCuttingDialog.md)\>

### <a id="CAMAPI_DotnetHelper_ToolCuttingControlHelper_GetSingleton"></a> GetSingleton\(\)

The calculator of CAM: one per CAM, with the active library of the user

```csharp
public static ComWrapper<ICAMAPI_ToolCuttingControl> GetSingleton()
```

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPI\_ToolCuttingControl](CAMAPI.CuttingControlInt.ICAMAPI_ToolCuttingControl.md)\>

### <a id="CAMAPI_DotnetHelper_ToolCuttingControlHelper_ShowWorkpieceMaterialWindow_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingControl__CAMAPI_CuttingControlInt_ICAMAPI_WorkpieceMaterialDialogOnApply_"></a> ShowWorkpieceMaterialWindow\(ComWrapper<ICAMAPI\_ToolCuttingControl\>, ICAMAPI\_WorkpieceMaterialDialogOnApply\)

Show the window of workpiece materials; <code class="paramref">onApply</code> receives the chosen material

```csharp
public static void ShowWorkpieceMaterialWindow(this ComWrapper<ICAMAPI_ToolCuttingControl> controlCom, ICAMAPI_WorkpieceMaterialDialogOnApply onApply)
```

#### Parameters

`controlCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPI\_ToolCuttingControl](CAMAPI.CuttingControlInt.ICAMAPI_ToolCuttingControl.md)\>

`onApply` [ICAMAPI\_WorkpieceMaterialDialogOnApply](CAMAPI.CuttingControlInt.ICAMAPI_WorkpieceMaterialDialogOnApply.md)

### <a id="CAMAPI_DotnetHelper_ToolCuttingControlHelper_ToolCuttingLibLocalServer_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingControl__"></a> ToolCuttingLibLocalServer\(ComWrapper<ICAMAPI\_ToolCuttingControl\>\)

Library of the calculator: lists of materials and cut methods, the calculation without the window

```csharp
public static ComWrapper<ICAMAPI_ToolCuttingLibLocalServer> ToolCuttingLibLocalServer(this ComWrapper<ICAMAPI_ToolCuttingControl> controlCom)
```

#### Parameters

`controlCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPI\_ToolCuttingControl](CAMAPI.CuttingControlInt.ICAMAPI_ToolCuttingControl.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPI\_ToolCuttingLibLocalServer](CAMAPI.CuttingLibraryInt.ICAMAPI_ToolCuttingLibLocalServer.md)\>

