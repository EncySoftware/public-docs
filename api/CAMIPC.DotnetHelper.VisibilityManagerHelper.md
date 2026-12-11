# <a id="CAMIPC_DotnetHelper_VisibilityManagerHelper"></a> Class VisibilityManagerHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcVisibilityManager](CAMIPC.ApplicationMainForm.ICamIpcVisibilityManager.md)

```csharp
public static class VisibilityManagerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[VisibilityManagerHelper](CAMIPC.DotnetHelper.VisibilityManagerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_VisibilityManagerHelper_GetActiveCSVisible_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcVisibilityManager__"></a> GetActiveCSVisible\(ComWrapper<ICamIpcVisibilityManager\>\)

The axes of the active coordinate system are shown in the 3D view

```csharp
public static bool GetActiveCSVisible(this ComWrapper<ICamIpcVisibilityManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcVisibilityManager](CAMIPC.ApplicationMainForm.ICamIpcVisibilityManager.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_VisibilityManagerHelper_GetGroundPlaneVisible_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcVisibilityManager__"></a> GetGroundPlaneVisible\(ComWrapper<ICamIpcVisibilityManager\>\)

The ground plane is shown in the 3D view

```csharp
public static bool GetGroundPlaneVisible(this ComWrapper<ICamIpcVisibilityManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcVisibilityManager](CAMIPC.ApplicationMainForm.ICamIpcVisibilityManager.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_VisibilityManagerHelper_GetMachineCSHidden_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcVisibilityManager__"></a> GetMachineCSHidden\(ComWrapper<ICamIpcVisibilityManager\>\)

The active coordinate systems the machine shows are hidden whatever the display settings

```csharp
public static bool GetMachineCSHidden(this ComWrapper<ICamIpcVisibilityManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcVisibilityManager](CAMIPC.ApplicationMainForm.ICamIpcVisibilityManager.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_VisibilityManagerHelper_GetModelItemEditingMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcVisibilityManager__"></a> GetModelItemEditingMode\(ComWrapper<ICamIpcVisibilityManager\>\)

Mode of editing model items is on

```csharp
public static bool GetModelItemEditingMode(this ComWrapper<ICamIpcVisibilityManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcVisibilityManager](CAMIPC.ApplicationMainForm.ICamIpcVisibilityManager.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_VisibilityManagerHelper_GetObjectVisibility_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcVisibilityManager__CAMAPI_ApplicationMainForm_TMainWorkMode_CAMAPI_ApplicationMainForm_TWorkObject_"></a> GetObjectVisibility\(ComWrapper<ICamIpcVisibilityManager\>, TMainWorkMode, TWorkObject\)

Get visibility of a 3D scene object in the specified work mode

```csharp
public static bool GetObjectVisibility(this ComWrapper<ICamIpcVisibilityManager> managerCom, TMainWorkMode mode, TWorkObject objectType)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcVisibilityManager](CAMIPC.ApplicationMainForm.ICamIpcVisibilityManager.md)\>

`mode` [TMainWorkMode](CAMAPI.ApplicationMainForm.TMainWorkMode.md)

`objectType` [TWorkObject](CAMAPI.ApplicationMainForm.TWorkObject.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_VisibilityManagerHelper_SetActiveCSVisible_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcVisibilityManager__System_Boolean_"></a> SetActiveCSVisible\(ComWrapper<ICamIpcVisibilityManager\>, bool\)

Show or hide the axes of the active coordinate system in the 3D view. The same display setting as the
"Active coordinate system" option of the application settings: global for all work modes and saved with the
settings, so set it back to the value read before when done.

```csharp
public static void SetActiveCSVisible(this ComWrapper<ICamIpcVisibilityManager> managerCom, bool value)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcVisibilityManager](CAMIPC.ApplicationMainForm.ICamIpcVisibilityManager.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_VisibilityManagerHelper_SetGroundPlaneVisible_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcVisibilityManager__System_Boolean_"></a> SetGroundPlaneVisible\(ComWrapper<ICamIpcVisibilityManager\>, bool\)

Show or hide the ground plane in the 3D view. The same display setting as the "Environment" item of the menu
of the view cube: global for all work modes and saved with the settings, so set it back to the value read
before when done.

```csharp
public static void SetGroundPlaneVisible(this ComWrapper<ICamIpcVisibilityManager> managerCom, bool value)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcVisibilityManager](CAMIPC.ApplicationMainForm.ICamIpcVisibilityManager.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_VisibilityManagerHelper_SetMachineCSHidden_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcVisibilityManager__System_Boolean_"></a> SetMachineCSHidden\(ComWrapper<ICamIpcVisibilityManager\>, bool\)

Hide the active coordinate systems the machine shows whatever the display settings, as the built-in item
properties window does while it shows the coordinate system of an item. Not saved: set it back to false when
done.

```csharp
public static void SetMachineCSHidden(this ComWrapper<ICamIpcVisibilityManager> managerCom, bool value)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcVisibilityManager](CAMIPC.ApplicationMainForm.ICamIpcVisibilityManager.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_VisibilityManagerHelper_SetModelItemEditingMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcVisibilityManager__System_Boolean_"></a> SetModelItemEditingMode\(ComWrapper<ICamIpcVisibilityManager\>, bool\)

Turn on the mode of editing model items, as the built-in item properties window does while it is open. Not
saved: set it back to false when done.

```csharp
public static void SetModelItemEditingMode(this ComWrapper<ICamIpcVisibilityManager> managerCom, bool value)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcVisibilityManager](CAMIPC.ApplicationMainForm.ICamIpcVisibilityManager.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_VisibilityManagerHelper_SetObjectVisibility_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcVisibilityManager__CAMAPI_ApplicationMainForm_TMainWorkMode_CAMAPI_ApplicationMainForm_TWorkObject_System_Boolean_"></a> SetObjectVisibility\(ComWrapper<ICamIpcVisibilityManager\>, TMainWorkMode, TWorkObject, bool\)

Set visibility of a 3D scene object in the specified work mode.
When <code class="paramref">mode</code> matches the currently active tab the scene
is repainted immediately; otherwise the change takes effect on the next
tab switch.

```csharp
public static void SetObjectVisibility(this ComWrapper<ICamIpcVisibilityManager> managerCom, TMainWorkMode mode, TWorkObject objectType, bool isVisible)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcVisibilityManager](CAMIPC.ApplicationMainForm.ICamIpcVisibilityManager.md)\>

`mode` [TMainWorkMode](CAMAPI.ApplicationMainForm.TMainWorkMode.md)

`objectType` [TWorkObject](CAMAPI.ApplicationMainForm.TWorkObject.md)

`isVisible` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

