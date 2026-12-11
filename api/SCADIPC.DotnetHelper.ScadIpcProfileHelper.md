# <a id="SCADIPC_DotnetHelper_ScadIpcProfileHelper"></a> Class ScadIpcProfileHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcProfile](SCADIPC.Model.IScadIpcProfile.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcProfileHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcProfileHelper](SCADIPC.DotnetHelper.ScadIpcProfileHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcProfileHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcProfile__"></a> GetInfo\(ComWrapper<IScadIpcProfile\>\)

```csharp
public static TScadApiProfileInfo GetInfo(this ComWrapper<IScadIpcProfile> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfile](SCADIPC.Model.IScadIpcProfile.md)\>

#### Returns

 [TScadApiProfileInfo](SCADAPI.Model.TScadApiProfileInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcProfileHelper_GetSegment_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcProfile__System_Int32_"></a> GetSegment\(ComWrapper<IScadIpcProfile\>, int\)

```csharp
public static ComWrapper<IScadIpcObject> GetSegment(this ComWrapper<IScadIpcProfile> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfile](SCADIPC.Model.IScadIpcProfile.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcProfileHelper_SetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcProfile__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcProfileGeometry__"></a> SetGeometry\(ComWrapper<IScadIpcProfile\>, ComWrapper<IScadIpcProfileGeometry\>?\)

```csharp
public static void SetGeometry(this ComWrapper<IScadIpcProfile> source, ComWrapper<IScadIpcProfileGeometry>? geometry)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfile](SCADIPC.Model.IScadIpcProfile.md)\>

`geometry` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfileGeometry](SCADIPC.Model.IScadIpcProfileGeometry.md)\>?

### <a id="SCADIPC_DotnetHelper_ScadIpcProfileHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcProfile__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadIpcProfile\>, out TResultStatus\)

```csharp
public static TScadApiProfileInfo TryGetInfo(this ComWrapper<IScadIpcProfile> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfile](SCADIPC.Model.IScadIpcProfile.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiProfileInfo](SCADAPI.Model.TScadApiProfileInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcProfileHelper_TryGetSegment_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcProfile__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSegment\(ComWrapper<IScadIpcProfile\>, int, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcObject> TryGetSegment(this ComWrapper<IScadIpcProfile> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfile](SCADIPC.Model.IScadIpcProfile.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcProfileHelper_TrySetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcProfile__CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcProfileGeometry__CAMAPI_ResultStatus_TResultStatus__"></a> TrySetGeometry\(ComWrapper<IScadIpcProfile\>, ComWrapper<IScadIpcProfileGeometry\>?, out TResultStatus\)

```csharp
public static void TrySetGeometry(this ComWrapper<IScadIpcProfile> source, ComWrapper<IScadIpcProfileGeometry>? geometry, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfile](SCADIPC.Model.IScadIpcProfile.md)\>

`geometry` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfileGeometry](SCADIPC.Model.IScadIpcProfileGeometry.md)\>?

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

