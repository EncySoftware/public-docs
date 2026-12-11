# <a id="CAMAPI_DotnetHelper_FiltersManagerHelper"></a> Class FiltersManagerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiFiltersManager](CAMAPI.ApplicationMainForm.ICamApiFiltersManager.md)

```csharp
public static class FiltersManagerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FiltersManagerHelper](CAMAPI.DotnetHelper.FiltersManagerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_FiltersManagerHelper_GetFilterEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiFiltersManager__CAMAPI_ApplicationMainForm_TWorkFilterType_"></a> GetFilterEnabled\(ComWrapper<ICamApiFiltersManager\>, TWorkFilterType\)

Get whether a geometry selection filter type is enabled

```csharp
public static bool GetFilterEnabled(this ComWrapper<ICamApiFiltersManager> managerCom, TWorkFilterType filterType)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFiltersManager](CAMAPI.ApplicationMainForm.ICamApiFiltersManager.md)\>

`filterType` [TWorkFilterType](CAMAPI.ApplicationMainForm.TWorkFilterType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FiltersManagerHelper_SetFilterEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiFiltersManager__CAMAPI_ApplicationMainForm_TWorkFilterType_System_Boolean_"></a> SetFilterEnabled\(ComWrapper<ICamApiFiltersManager\>, TWorkFilterType, bool\)

Enable or disable a geometry selection filter type.
The change is applied immediately to the 3D viewport.

```csharp
public static void SetFilterEnabled(this ComWrapper<ICamApiFiltersManager> managerCom, TWorkFilterType filterType, bool isEnabled)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFiltersManager](CAMAPI.ApplicationMainForm.ICamApiFiltersManager.md)\>

`filterType` [TWorkFilterType](CAMAPI.ApplicationMainForm.TWorkFilterType.md)

`isEnabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

