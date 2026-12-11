# <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveHelper"></a> Class ScadIpcSpaceCurveHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcSpaceCurveHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcSpaceCurveHelper](SCADIPC.DotnetHelper.ScadIpcSpaceCurveHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurve__"></a> GetInfo\(ComWrapper<IScadIpcSpaceCurve\>\)

```csharp
public static TScadApiSpaceCurveInfo GetInfo(this ComWrapper<IScadIpcSpaceCurve> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md)\>

#### Returns

 [TScadApiSpaceCurveInfo](SCADAPI.Model.TScadApiSpaceCurveInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveHelper_GetNode_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurve__System_Int32_"></a> GetNode\(ComWrapper<IScadIpcSpaceCurve\>, int\)

Get a segment endpoint node. This is available for curves
            built by the two-node segment builder; PointIndex is zero-based.

```csharp
public static TScadApiSpaceCurveNode GetNode(this ComWrapper<IScadIpcSpaceCurve> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TScadApiSpaceCurveNode](SCADAPI.Model.TScadApiSpaceCurveNode.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveHelper_GetPoint_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurve__System_Int32_"></a> GetPoint\(ComWrapper<IScadIpcSpaceCurve\>, int\)

Read a copied polyline point in world coordinates, in model units.

```csharp
public static TST3DPoint GetPoint(this ComWrapper<IScadIpcSpaceCurve> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveHelper_GetSource_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurve__System_Int32_"></a> GetSource\(ComWrapper<IScadIpcSpaceCurve\>, int\)

```csharp
public static TScadApiSpaceCurveSource GetSource(this ComWrapper<IScadIpcSpaceCurve> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TScadApiSpaceCurveSource](SCADAPI.Model.TScadApiSpaceCurveSource.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurve__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadIpcSpaceCurve\>, out TResultStatus\)

```csharp
public static TScadApiSpaceCurveInfo TryGetInfo(this ComWrapper<IScadIpcSpaceCurve> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiSpaceCurveInfo](SCADAPI.Model.TScadApiSpaceCurveInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveHelper_TryGetNode_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurve__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetNode\(ComWrapper<IScadIpcSpaceCurve\>, int, out TResultStatus\)

```csharp
public static TScadApiSpaceCurveNode TryGetNode(this ComWrapper<IScadIpcSpaceCurve> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiSpaceCurveNode](SCADAPI.Model.TScadApiSpaceCurveNode.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveHelper_TryGetPoint_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurve__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetPoint\(ComWrapper<IScadIpcSpaceCurve\>, int, out TResultStatus\)

```csharp
public static TST3DPoint TryGetPoint(this ComWrapper<IScadIpcSpaceCurve> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveHelper_TryGetSource_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurve__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSource\(ComWrapper<IScadIpcSpaceCurve\>, int, out TResultStatus\)

```csharp
public static TScadApiSpaceCurveSource TryGetSource(this ComWrapper<IScadIpcSpaceCurve> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurve](SCADIPC.Model.IScadIpcSpaceCurve.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiSpaceCurveSource](SCADAPI.Model.TScadApiSpaceCurveSource.md)

