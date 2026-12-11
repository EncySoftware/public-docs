# <a id="CAMAPI_ApplicationMainForm_ICamApiVisibilityManager"></a> Interface ICamApiVisibilityManager

Namespace: [CAMAPI.ApplicationMainForm](CAMAPI.ApplicationMainForm.md)  
Assembly: CAMAPI.ApplicationMainForm.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("E2C8F201-EFB2-4647-B426-21DCF0D75D7E")]
public interface ICamApiVisibilityManager
```

## Properties

### <a id="CAMAPI_ApplicationMainForm_ICamApiVisibilityManager_ActiveCSVisible"></a> ActiveCSVisible

```csharp
bool ActiveCSVisible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ApplicationMainForm_ICamApiVisibilityManager_GroundPlaneVisible"></a> GroundPlaneVisible

```csharp
bool GroundPlaneVisible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ApplicationMainForm_ICamApiVisibilityManager_MachineCSHidden"></a> MachineCSHidden

```csharp
bool MachineCSHidden { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ApplicationMainForm_ICamApiVisibilityManager_ModelItemEditingMode"></a> ModelItemEditingMode

```csharp
bool ModelItemEditingMode { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMAPI_ApplicationMainForm_ICamApiVisibilityManager_GetObjectVisibility_CAMAPI_ApplicationMainForm_TMainWorkMode_CAMAPI_ApplicationMainForm_TWorkObject_"></a> GetObjectVisibility\(TMainWorkMode, TWorkObject\)

```csharp
bool GetObjectVisibility(TMainWorkMode Mode, TWorkObject ObjectType)
```

#### Parameters

`Mode` [TMainWorkMode](CAMAPI.ApplicationMainForm.TMainWorkMode.md)

`ObjectType` [TWorkObject](CAMAPI.ApplicationMainForm.TWorkObject.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ApplicationMainForm_ICamApiVisibilityManager_SetObjectVisibility_CAMAPI_ApplicationMainForm_TMainWorkMode_CAMAPI_ApplicationMainForm_TWorkObject_System_Boolean_"></a> SetObjectVisibility\(TMainWorkMode, TWorkObject, bool\)

```csharp
void SetObjectVisibility(TMainWorkMode Mode, TWorkObject ObjectType, bool IsVisible)
```

#### Parameters

`Mode` [TMainWorkMode](CAMAPI.ApplicationMainForm.TMainWorkMode.md)

`ObjectType` [TWorkObject](CAMAPI.ApplicationMainForm.TWorkObject.md)

`IsVisible` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

