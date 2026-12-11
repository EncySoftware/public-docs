# <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveChainHelper"></a> Class ScadIpcSpaceCurveChainHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcSpaceCurveChain](SCADIPC.Model.IScadIpcSpaceCurveChain.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcSpaceCurveChainHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcSpaceCurveChainHelper](SCADIPC.DotnetHelper.ScadIpcSpaceCurveChainHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveChainHelper_AddSource_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurveChain__System_Int64_System_Int64_"></a> AddSource\(ComWrapper<IScadIpcSpaceCurveChain\>, long, long\)

```csharp
public static void AddSource(this ComWrapper<IScadIpcSpaceCurveChain> source, long planeId, long objectId)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveChain](SCADIPC.Model.IScadIpcSpaceCurveChain.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`objectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveChainHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurveChain__"></a> Clear\(ComWrapper<IScadIpcSpaceCurveChain\>\)

```csharp
public static void Clear(this ComWrapper<IScadIpcSpaceCurveChain> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveChain](SCADIPC.Model.IScadIpcSpaceCurveChain.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveChainHelper_GetCount_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurveChain__"></a> GetCount\(ComWrapper<IScadIpcSpaceCurveChain\>\)

```csharp
public static int GetCount(this ComWrapper<IScadIpcSpaceCurveChain> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveChain](SCADIPC.Model.IScadIpcSpaceCurveChain.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveChainHelper_GetSource_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurveChain__System_Int32_"></a> GetSource\(ComWrapper<IScadIpcSpaceCurveChain\>, int\)

```csharp
public static TScadApiSpaceCurveSource GetSource(this ComWrapper<IScadIpcSpaceCurveChain> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveChain](SCADIPC.Model.IScadIpcSpaceCurveChain.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TScadApiSpaceCurveSource](SCADAPI.Model.TScadApiSpaceCurveSource.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveChainHelper_TryAddSource_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurveChain__System_Int64_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddSource\(ComWrapper<IScadIpcSpaceCurveChain\>, long, long, out TResultStatus\)

```csharp
public static void TryAddSource(this ComWrapper<IScadIpcSpaceCurveChain> source, long planeId, long objectId, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveChain](SCADIPC.Model.IScadIpcSpaceCurveChain.md)\>

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`objectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveChainHelper_TryClear_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurveChain__CAMAPI_ResultStatus_TResultStatus__"></a> TryClear\(ComWrapper<IScadIpcSpaceCurveChain\>, out TResultStatus\)

```csharp
public static void TryClear(this ComWrapper<IScadIpcSpaceCurveChain> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveChain](SCADIPC.Model.IScadIpcSpaceCurveChain.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveChainHelper_TryGetCount_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurveChain__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetCount\(ComWrapper<IScadIpcSpaceCurveChain\>, out TResultStatus\)

```csharp
public static int TryGetCount(this ComWrapper<IScadIpcSpaceCurveChain> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveChain](SCADIPC.Model.IScadIpcSpaceCurveChain.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcSpaceCurveChainHelper_TryGetSource_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcSpaceCurveChain__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSource\(ComWrapper<IScadIpcSpaceCurveChain\>, int, out TResultStatus\)

```csharp
public static TScadApiSpaceCurveSource TryGetSource(this ComWrapper<IScadIpcSpaceCurveChain> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpaceCurveChain](SCADIPC.Model.IScadIpcSpaceCurveChain.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiSpaceCurveSource](SCADAPI.Model.TScadApiSpaceCurveSource.md)

