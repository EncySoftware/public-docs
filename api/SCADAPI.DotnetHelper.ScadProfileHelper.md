# <a id="SCADAPI_DotnetHelper_ScadProfileHelper"></a> Class ScadProfileHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

In-process SCAD API. Call on the application main thread and dispose returned wrappers.

```csharp
public static class ScadProfileHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadProfileHelper](SCADAPI.DotnetHelper.ScadProfileHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadProfileHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiProfile__"></a> GetInfo\(ComWrapper<IScadApiProfile\>\)

```csharp
public static TScadApiProfileInfo GetInfo(this ComWrapper<IScadApiProfile> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfile](SCADAPI.Model.IScadApiProfile.md)\>

#### Returns

 [TScadApiProfileInfo](SCADAPI.Model.TScadApiProfileInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadProfileHelper_GetSegment_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiProfile__System_Int32_"></a> GetSegment\(ComWrapper<IScadApiProfile\>, int\)

```csharp
public static ComWrapper<IScadApiObject> GetSegment(this ComWrapper<IScadApiProfile> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfile](SCADAPI.Model.IScadApiProfile.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadProfileHelper_SetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiProfile__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiProfileGeometry__"></a> SetGeometry\(ComWrapper<IScadApiProfile\>, ComWrapper<IScadApiProfileGeometry\>\)

```csharp
public static void SetGeometry(this ComWrapper<IScadApiProfile> source, ComWrapper<IScadApiProfileGeometry> geometry)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfile](SCADAPI.Model.IScadApiProfile.md)\>

`geometry` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfileGeometry](SCADAPI.Model.IScadApiProfileGeometry.md)\>

### <a id="SCADAPI_DotnetHelper_ScadProfileHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiProfile__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadApiProfile\>, out TResultStatus\)

```csharp
public static TScadApiProfileInfo TryGetInfo(this ComWrapper<IScadApiProfile> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfile](SCADAPI.Model.IScadApiProfile.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiProfileInfo](SCADAPI.Model.TScadApiProfileInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadProfileHelper_TryGetSegment_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiProfile__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSegment\(ComWrapper<IScadApiProfile\>, int, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiObject> TryGetSegment(this ComWrapper<IScadApiProfile> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfile](SCADAPI.Model.IScadApiProfile.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadProfileHelper_TrySetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiProfile__CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiProfileGeometry__CAMAPI_ResultStatus_TResultStatus__"></a> TrySetGeometry\(ComWrapper<IScadApiProfile\>, ComWrapper<IScadApiProfileGeometry\>, out TResultStatus\)

```csharp
public static void TrySetGeometry(this ComWrapper<IScadApiProfile> source, ComWrapper<IScadApiProfileGeometry> geometry, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfile](SCADAPI.Model.IScadApiProfile.md)\>

`geometry` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfileGeometry](SCADAPI.Model.IScadApiProfileGeometry.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

