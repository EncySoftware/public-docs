# <a id="SCADIPC_DotnetHelper_ScadIpcBlockBuilderHelper"></a> Class ScadIpcBlockBuilderHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcBlockBuilder](SCADIPC.Model.IScadIpcBlockBuilder.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcBlockBuilderHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcBlockBuilderHelper](SCADIPC.DotnetHelper.ScadIpcBlockBuilderHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockBuilderHelper_AddObject_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockBuilder__System_Int64_"></a> AddObject\(ComWrapper<IScadIpcBlockBuilder\>, long\)

```csharp
public static void AddObject(this ComWrapper<IScadIpcBlockBuilder> source, long id)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockBuilder](SCADIPC.Model.IScadIpcBlockBuilder.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockBuilderHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockBuilder__"></a> Clear\(ComWrapper<IScadIpcBlockBuilder\>\)

```csharp
public static void Clear(this ComWrapper<IScadIpcBlockBuilder> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockBuilder](SCADIPC.Model.IScadIpcBlockBuilder.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockBuilderHelper_GetCount_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockBuilder__"></a> GetCount\(ComWrapper<IScadIpcBlockBuilder\>\)

```csharp
public static int GetCount(this ComWrapper<IScadIpcBlockBuilder> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockBuilder](SCADIPC.Model.IScadIpcBlockBuilder.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockBuilderHelper_GetObjectId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockBuilder__System_Int32_"></a> GetObjectId\(ComWrapper<IScadIpcBlockBuilder\>, int\)

```csharp
public static long GetObjectId(this ComWrapper<IScadIpcBlockBuilder> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockBuilder](SCADIPC.Model.IScadIpcBlockBuilder.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockBuilderHelper_TryAddObject_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockBuilder__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddObject\(ComWrapper<IScadIpcBlockBuilder\>, long, out TResultStatus\)

```csharp
public static void TryAddObject(this ComWrapper<IScadIpcBlockBuilder> source, long id, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockBuilder](SCADIPC.Model.IScadIpcBlockBuilder.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockBuilderHelper_TryClear_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockBuilder__CAMAPI_ResultStatus_TResultStatus__"></a> TryClear\(ComWrapper<IScadIpcBlockBuilder\>, out TResultStatus\)

```csharp
public static void TryClear(this ComWrapper<IScadIpcBlockBuilder> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockBuilder](SCADIPC.Model.IScadIpcBlockBuilder.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockBuilderHelper_TryGetCount_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockBuilder__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetCount\(ComWrapper<IScadIpcBlockBuilder\>, out TResultStatus\)

```csharp
public static int TryGetCount(this ComWrapper<IScadIpcBlockBuilder> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockBuilder](SCADIPC.Model.IScadIpcBlockBuilder.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcBlockBuilderHelper_TryGetObjectId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcBlockBuilder__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetObjectId\(ComWrapper<IScadIpcBlockBuilder\>, int, out TResultStatus\)

```csharp
public static long TryGetObjectId(this ComWrapper<IScadIpcBlockBuilder> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockBuilder](SCADIPC.Model.IScadIpcBlockBuilder.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

