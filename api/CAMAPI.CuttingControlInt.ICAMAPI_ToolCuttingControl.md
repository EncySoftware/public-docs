# <a id="CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingControl"></a> Interface ICAMAPI\_ToolCuttingControl

Namespace: [CAMAPI.CuttingControlInt](CAMAPI.CuttingControlInt.md)  
Assembly: CAMAPI.CuttingControlInt.dll  

```csharp
[Guid("21AD6635-20EF-4FD3-B51A-E8DFDD5374B2")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICAMAPI_ToolCuttingControl
```

## Properties

### <a id="CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingControl_ToolCuttingLibLocalServer"></a> ToolCuttingLibLocalServer

```csharp
ICAMAPI_ToolCuttingLibLocalServer ToolCuttingLibLocalServer { get; }
```

#### Property Value

 [ICAMAPI\_ToolCuttingLibLocalServer](CAMAPI.CuttingLibraryInt.ICAMAPI_ToolCuttingLibLocalServer.md)

## Methods

### <a id="CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingControl_CreateToolCuttingForm_System_String_System_Double_System_Double_CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialogOnApply_"></a> CreateToolCuttingForm\(string, double, double, ICAMAPI\_ToolCuttingDialogOnApply\)

```csharp
ICAMAPI_ToolCuttingDialog CreateToolCuttingForm(string ToolName, double ToolDiameter, double ToolLength, ICAMAPI_ToolCuttingDialogOnApply OnApply)
```

#### Parameters

`ToolName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ToolDiameter` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ToolLength` [double](https://learn.microsoft.com/dotnet/api/system.double)

`OnApply` [ICAMAPI\_ToolCuttingDialogOnApply](CAMAPI.CuttingControlInt.ICAMAPI\_ToolCuttingDialogOnApply.md)

#### Returns

 [ICAMAPI\_ToolCuttingDialog](CAMAPI.CuttingControlInt.ICAMAPI\_ToolCuttingDialog.md)

### <a id="CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingControl_ShowWorkpieceMaterialWindow_CAMAPI_CuttingControlInt_ICAMAPI_WorkpieceMaterialDialogOnApply_"></a> ShowWorkpieceMaterialWindow\(ICAMAPI\_WorkpieceMaterialDialogOnApply\)

```csharp
void ShowWorkpieceMaterialWindow(ICAMAPI_WorkpieceMaterialDialogOnApply WorkpieceMaterialDialogOnApply)
```

#### Parameters

`WorkpieceMaterialDialogOnApply` [ICAMAPI\_WorkpieceMaterialDialogOnApply](CAMAPI.CuttingControlInt.ICAMAPI\_WorkpieceMaterialDialogOnApply.md)

