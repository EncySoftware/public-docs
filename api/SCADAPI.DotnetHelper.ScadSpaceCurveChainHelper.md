# <a id="SCADAPI_DotnetHelper_ScadSpaceCurveChainHelper"></a> Class ScadSpaceCurveChainHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Build ordered chains of planar and spatial source curves.

```csharp
public static class ScadSpaceCurveChainHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadSpaceCurveChainHelper](SCADAPI.DotnetHelper.ScadSpaceCurveChainHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveChainHelper_AddSource_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurveChain__System_Int64_System_Int64_"></a> AddSource\(ComWrapper<IScadApiSpaceCurveChain\>, long, long\)

```csharp
public static void AddSource(this ComWrapper<IScadApiSpaceCurveChain> source, long planeId, long objectId)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveChain](SCADAPI.Model.IScadApiSpaceCurveChain.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`objectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveChainHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurveChain__"></a> Clear\(ComWrapper<IScadApiSpaceCurveChain\>\)

```csharp
public static void Clear(this ComWrapper<IScadApiSpaceCurveChain> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveChain](SCADAPI.Model.IScadApiSpaceCurveChain.md)\>

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveChainHelper_GetCount_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurveChain__"></a> GetCount\(ComWrapper<IScadApiSpaceCurveChain\>\)

```csharp
public static int GetCount(this ComWrapper<IScadApiSpaceCurveChain> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveChain](SCADAPI.Model.IScadApiSpaceCurveChain.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveChainHelper_GetSource_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurveChain__System_Int32_"></a> GetSource\(ComWrapper<IScadApiSpaceCurveChain\>, int\)

```csharp
public static TScadApiSpaceCurveSource GetSource(this ComWrapper<IScadApiSpaceCurveChain> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveChain](SCADAPI.Model.IScadApiSpaceCurveChain.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TScadApiSpaceCurveSource](SCADAPI.Model.TScadApiSpaceCurveSource.md)

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveChainHelper_TryAddSource_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurveChain__System_Int64_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddSource\(ComWrapper<IScadApiSpaceCurveChain\>, long, long, out TResultStatus\)

```csharp
public static void TryAddSource(this ComWrapper<IScadApiSpaceCurveChain> source, long planeId, long objectId, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveChain](SCADAPI.Model.IScadApiSpaceCurveChain.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`objectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveChainHelper_TryClear_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurveChain__CAMAPI_ResultStatus_TResultStatus__"></a> TryClear\(ComWrapper<IScadApiSpaceCurveChain\>, out TResultStatus\)

```csharp
public static void TryClear(this ComWrapper<IScadApiSpaceCurveChain> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveChain](SCADAPI.Model.IScadApiSpaceCurveChain.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveChainHelper_TryGetCount_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurveChain__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetCount\(ComWrapper<IScadApiSpaceCurveChain\>, out TResultStatus\)

```csharp
public static int TryGetCount(this ComWrapper<IScadApiSpaceCurveChain> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveChain](SCADAPI.Model.IScadApiSpaceCurveChain.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadSpaceCurveChainHelper_TryGetSource_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSpaceCurveChain__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSource\(ComWrapper<IScadApiSpaceCurveChain\>, int, out TResultStatus\)

```csharp
public static TScadApiSpaceCurveSource TryGetSource(this ComWrapper<IScadApiSpaceCurveChain> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpaceCurveChain](SCADAPI.Model.IScadApiSpaceCurveChain.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiSpaceCurveSource](SCADAPI.Model.TScadApiSpaceCurveSource.md)

