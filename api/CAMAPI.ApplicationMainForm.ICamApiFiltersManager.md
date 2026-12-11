# <a id="CAMAPI_ApplicationMainForm_ICamApiFiltersManager"></a> Interface ICamApiFiltersManager

Namespace: [CAMAPI.ApplicationMainForm](CAMAPI.ApplicationMainForm.md)  
Assembly: CAMAPI.ApplicationMainForm.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("59D7D2E1-AF94-4ABD-82F8-8FAD7EDB8156")]
public interface ICamApiFiltersManager
```

## Methods

### <a id="CAMAPI_ApplicationMainForm_ICamApiFiltersManager_GetFilterEnabled_CAMAPI_ApplicationMainForm_TWorkFilterType_"></a> GetFilterEnabled\(TWorkFilterType\)

```csharp
bool GetFilterEnabled(TWorkFilterType FilterType)
```

#### Parameters

`FilterType` [TWorkFilterType](CAMAPI.ApplicationMainForm.TWorkFilterType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ApplicationMainForm_ICamApiFiltersManager_SetFilterEnabled_CAMAPI_ApplicationMainForm_TWorkFilterType_System_Boolean_"></a> SetFilterEnabled\(TWorkFilterType, bool\)

```csharp
void SetFilterEnabled(TWorkFilterType FilterType, bool IsEnabled)
```

#### Parameters

`FilterType` [TWorkFilterType](CAMAPI.ApplicationMainForm.TWorkFilterType.md)

`IsEnabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

