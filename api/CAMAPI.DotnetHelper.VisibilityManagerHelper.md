# <a id="CAMAPI_DotnetHelper_VisibilityManagerHelper"></a> Class VisibilityManagerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiVisibilityManager](CAMAPI.ApplicationMainForm.ICamApiVisibilityManager.md)

```csharp
public static class VisibilityManagerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[VisibilityManagerHelper](CAMAPI.DotnetHelper.VisibilityManagerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_VisibilityManagerHelper_GetActiveCSVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiVisibilityManager__"></a> GetActiveCSVisible\(ComWrapper<ICamApiVisibilityManager\>\)

The axes of the active coordinate system are shown in the 3D view

```csharp
public static bool GetActiveCSVisible(this ComWrapper<ICamApiVisibilityManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisibilityManager](CAMAPI.ApplicationMainForm.ICamApiVisibilityManager.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_VisibilityManagerHelper_GetGroundPlaneVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiVisibilityManager__"></a> GetGroundPlaneVisible\(ComWrapper<ICamApiVisibilityManager\>\)

The ground plane is shown in the 3D view

```csharp
public static bool GetGroundPlaneVisible(this ComWrapper<ICamApiVisibilityManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisibilityManager](CAMAPI.ApplicationMainForm.ICamApiVisibilityManager.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_VisibilityManagerHelper_GetMachineCSHidden_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiVisibilityManager__"></a> GetMachineCSHidden\(ComWrapper<ICamApiVisibilityManager\>\)

The active coordinate systems the machine shows are hidden whatever the display settings

```csharp
public static bool GetMachineCSHidden(this ComWrapper<ICamApiVisibilityManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisibilityManager](CAMAPI.ApplicationMainForm.ICamApiVisibilityManager.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_VisibilityManagerHelper_GetModelItemEditingMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiVisibilityManager__"></a> GetModelItemEditingMode\(ComWrapper<ICamApiVisibilityManager\>\)

Mode of editing model items is on

```csharp
public static bool GetModelItemEditingMode(this ComWrapper<ICamApiVisibilityManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisibilityManager](CAMAPI.ApplicationMainForm.ICamApiVisibilityManager.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_VisibilityManagerHelper_GetObjectVisibility_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiVisibilityManager__CAMAPI_ApplicationMainForm_TMainWorkMode_CAMAPI_ApplicationMainForm_TWorkObject_"></a> GetObjectVisibility\(ComWrapper<ICamApiVisibilityManager\>, TMainWorkMode, TWorkObject\)

Get visibility of a 3D scene object in the specified work mode

```csharp
public static bool GetObjectVisibility(this ComWrapper<ICamApiVisibilityManager> managerCom, TMainWorkMode mode, TWorkObject objectType)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisibilityManager](CAMAPI.ApplicationMainForm.ICamApiVisibilityManager.md)\>

`mode` [TMainWorkMode](CAMAPI.ApplicationMainForm.TMainWorkMode.md)

`objectType` [TWorkObject](CAMAPI.ApplicationMainForm.TWorkObject.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_VisibilityManagerHelper_SetActiveCSVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiVisibilityManager__System_Boolean_"></a> SetActiveCSVisible\(ComWrapper<ICamApiVisibilityManager\>, bool\)

Show or hide the axes of the active coordinate system in the 3D view. The same display setting as the
"Active coordinate system" option of the application settings: global for all work modes and saved with the
settings, so set it back to the value read before when done.

```csharp
public static void SetActiveCSVisible(this ComWrapper<ICamApiVisibilityManager> managerCom, bool value)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisibilityManager](CAMAPI.ApplicationMainForm.ICamApiVisibilityManager.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_VisibilityManagerHelper_SetGroundPlaneVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiVisibilityManager__System_Boolean_"></a> SetGroundPlaneVisible\(ComWrapper<ICamApiVisibilityManager\>, bool\)

Show or hide the ground plane in the 3D view. The same display setting as the "Environment" item of the menu
of the view cube: global for all work modes and saved with the settings, so set it back to the value read
before when done.

```csharp
public static void SetGroundPlaneVisible(this ComWrapper<ICamApiVisibilityManager> managerCom, bool value)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisibilityManager](CAMAPI.ApplicationMainForm.ICamApiVisibilityManager.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_VisibilityManagerHelper_SetMachineCSHidden_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiVisibilityManager__System_Boolean_"></a> SetMachineCSHidden\(ComWrapper<ICamApiVisibilityManager\>, bool\)

Hide the active coordinate systems the machine shows whatever the display settings, as the built-in item
properties window does while it shows the coordinate system of an item. Not saved: set it back to false when
done. Stays false while no machine is shown.

```csharp
public static void SetMachineCSHidden(this ComWrapper<ICamApiVisibilityManager> managerCom, bool value)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisibilityManager](CAMAPI.ApplicationMainForm.ICamApiVisibilityManager.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_VisibilityManagerHelper_SetModelItemEditingMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiVisibilityManager__System_Boolean_"></a> SetModelItemEditingMode\(ComWrapper<ICamApiVisibilityManager\>, bool\)

Turn on the mode of editing model items, as the built-in item properties window does while it is open: the
selected items of the model formers of the operation are shown even where the display of their former is off,
and curves are picked through the model. Not saved: set it back to false when done.

```csharp
public static void SetModelItemEditingMode(this ComWrapper<ICamApiVisibilityManager> managerCom, bool value)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisibilityManager](CAMAPI.ApplicationMainForm.ICamApiVisibilityManager.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_VisibilityManagerHelper_SetObjectVisibility_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiVisibilityManager__CAMAPI_ApplicationMainForm_TMainWorkMode_CAMAPI_ApplicationMainForm_TWorkObject_System_Boolean_"></a> SetObjectVisibility\(ComWrapper<ICamApiVisibilityManager\>, TMainWorkMode, TWorkObject, bool\)

Set visibility of a 3D scene object in the specified work mode.
When <code class="paramref">mode</code> matches the currently active tab the scene
is repainted immediately; otherwise the change takes effect on the next
tab switch.

```csharp
public static void SetObjectVisibility(this ComWrapper<ICamApiVisibilityManager> managerCom, TMainWorkMode mode, TWorkObject objectType, bool isVisible)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisibilityManager](CAMAPI.ApplicationMainForm.ICamApiVisibilityManager.md)\>

`mode` [TMainWorkMode](CAMAPI.ApplicationMainForm.TMainWorkMode.md)

`objectType` [TWorkObject](CAMAPI.ApplicationMainForm.TWorkObject.md)

`isVisible` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

