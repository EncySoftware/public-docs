# <a id="CAMIPC_DotnetHelper_FiltersManagerHelper"></a> Class FiltersManagerHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcFiltersManager](CAMIPC.ApplicationMainForm.ICamIpcFiltersManager.md)

```csharp
public static class FiltersManagerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FiltersManagerHelper](CAMIPC.DotnetHelper.FiltersManagerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_FiltersManagerHelper_GetFilterEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcFiltersManager__CAMAPI_ApplicationMainForm_TWorkFilterType_"></a> GetFilterEnabled\(ComWrapper<ICamIpcFiltersManager\>, TWorkFilterType\)

Get whether a geometry selection filter type is enabled

```csharp
public static bool GetFilterEnabled(this ComWrapper<ICamIpcFiltersManager> managerCom, TWorkFilterType filterType)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFiltersManager](CAMIPC.ApplicationMainForm.ICamIpcFiltersManager.md)\>

`filterType` [TWorkFilterType](CAMAPI.ApplicationMainForm.TWorkFilterType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FiltersManagerHelper_SetFilterEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcFiltersManager__CAMAPI_ApplicationMainForm_TWorkFilterType_System_Boolean_"></a> SetFilterEnabled\(ComWrapper<ICamIpcFiltersManager\>, TWorkFilterType, bool\)

Enable or disable a geometry selection filter type.
The change is applied immediately to the 3D viewport.

```csharp
public static void SetFilterEnabled(this ComWrapper<ICamIpcFiltersManager> managerCom, TWorkFilterType filterType, bool isEnabled)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFiltersManager](CAMIPC.ApplicationMainForm.ICamIpcFiltersManager.md)\>

`filterType` [TWorkFilterType](CAMAPI.ApplicationMainForm.TWorkFilterType.md)

`isEnabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

