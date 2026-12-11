# <a id="CAMAPI_DotnetHelper_OnHotkeyExecute"></a> Delegate OnHotkeyExecute

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Delegate fired when a plugin hotkey is pressed, receiving the CAM application.

```csharp
public delegate void OnHotkeyExecute(ComWrapper<ICamApiApplication> applicationCom)
```

#### Parameters

`applicationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

