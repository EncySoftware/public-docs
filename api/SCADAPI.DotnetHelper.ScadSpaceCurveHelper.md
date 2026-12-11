# <a id="SCADAPI_DotnetHelper_ScadSpaceCurveHelper"></a> Class ScadSpaceCurveHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Read and delete committed spatial curves.

```csharp
public static class ScadSpaceCurveHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadSpaceCurveHelper](SCADAPI.DotnetHelper.ScadSpaceCurveHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurve__"></a> GetInfo\(ComWrapper<IScadApiSpaceCurve\>\)

```csharp
public static TScadApiSpaceCurveInfo GetInfo(this ComWrapper<IScadApiSpaceCurve> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurve](SCADAPI.Model.IScadApiSpaceCurve.md)\>

#### Returns

 [TScadApiSpaceCurveInfo](SCADAPI.Model.TScadApiSpaceCurveInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveHelper_GetNode_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurve__System_Int32_"></a> GetNode\(ComWrapper<IScadApiSpaceCurve\>, int\)

```csharp
public static TScadApiSpaceCurveNode GetNode(this ComWrapper<IScadApiSpaceCurve> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurve](SCADAPI.Model.IScadApiSpaceCurve.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TScadApiSpaceCurveNode](SCADAPI.Model.TScadApiSpaceCurveNode.md)

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveHelper_GetPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurve__System_Int32_"></a> GetPoint\(ComWrapper<IScadApiSpaceCurve\>, int\)

```csharp
public static TST3DPoint GetPoint(this ComWrapper<IScadApiSpaceCurve> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurve](SCADAPI.Model.IScadApiSpaceCurve.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveHelper_GetSource_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurve__System_Int32_"></a> GetSource\(ComWrapper<IScadApiSpaceCurve\>, int\)

```csharp
public static TScadApiSpaceCurveSource GetSource(this ComWrapper<IScadApiSpaceCurve> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurve](SCADAPI.Model.IScadApiSpaceCurve.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TScadApiSpaceCurveSource](SCADAPI.Model.TScadApiSpaceCurveSource.md)

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurve__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadApiSpaceCurve\>, out TResultStatus\)

```csharp
public static TScadApiSpaceCurveInfo TryGetInfo(this ComWrapper<IScadApiSpaceCurve> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurve](SCADAPI.Model.IScadApiSpaceCurve.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiSpaceCurveInfo](SCADAPI.Model.TScadApiSpaceCurveInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveHelper_TryGetNode_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurve__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetNode\(ComWrapper<IScadApiSpaceCurve\>, int, out TResultStatus\)

```csharp
public static TScadApiSpaceCurveNode TryGetNode(this ComWrapper<IScadApiSpaceCurve> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurve](SCADAPI.Model.IScadApiSpaceCurve.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiSpaceCurveNode](SCADAPI.Model.TScadApiSpaceCurveNode.md)

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveHelper_TryGetPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurve__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetPoint\(ComWrapper<IScadApiSpaceCurve\>, int, out TResultStatus\)

```csharp
public static TST3DPoint TryGetPoint(this ComWrapper<IScadApiSpaceCurve> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurve](SCADAPI.Model.IScadApiSpaceCurve.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveHelper_TryGetSource_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurve__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSource\(ComWrapper<IScadApiSpaceCurve\>, int, out TResultStatus\)

```csharp
public static TScadApiSpaceCurveSource TryGetSource(this ComWrapper<IScadApiSpaceCurve> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurve](SCADAPI.Model.IScadApiSpaceCurve.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiSpaceCurveSource](SCADAPI.Model.TScadApiSpaceCurveSource.md)

