# <a id="SCADAPI_DotnetHelper_ScadBlockBuilderHelper"></a> Class ScadBlockBuilderHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Native operations on a geometric BlockBuilder.

```csharp
public static class ScadBlockBuilderHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadBlockBuilderHelper](SCADAPI.DotnetHelper.ScadBlockBuilderHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadBlockBuilderHelper_AddObject_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockBuilder__System_Int64_"></a> AddObject\(ComWrapper<IScadApiBlockBuilder\>, long\)

AddObject through the native SCAD status contract.

```csharp
public static void AddObject(this ComWrapper<IScadApiBlockBuilder> source, long id)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockBuilder](SCADAPI.Model.IScadApiBlockBuilder.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadBlockBuilderHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockBuilder__"></a> Clear\(ComWrapper<IScadApiBlockBuilder\>\)

Clear through the native SCAD status contract.

```csharp
public static void Clear(this ComWrapper<IScadApiBlockBuilder> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockBuilder](SCADAPI.Model.IScadApiBlockBuilder.md)\>

### <a id="SCADAPI_DotnetHelper_ScadBlockBuilderHelper_GetCount_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockBuilder__"></a> GetCount\(ComWrapper<IScadApiBlockBuilder\>\)

GetCount through the native SCAD status contract.

```csharp
public static int GetCount(this ComWrapper<IScadApiBlockBuilder> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockBuilder](SCADAPI.Model.IScadApiBlockBuilder.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadBlockBuilderHelper_GetObjectId_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockBuilder__System_Int32_"></a> GetObjectId\(ComWrapper<IScadApiBlockBuilder\>, int\)

GetObjectId through the native SCAD status contract.

```csharp
public static long GetObjectId(this ComWrapper<IScadApiBlockBuilder> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockBuilder](SCADAPI.Model.IScadApiBlockBuilder.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadBlockBuilderHelper_TryAddObject_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockBuilder__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddObject\(ComWrapper<IScadApiBlockBuilder\>, long, out TResultStatus\)

AddObject and return the native status.

```csharp
public static void TryAddObject(this ComWrapper<IScadApiBlockBuilder> source, long id, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockBuilder](SCADAPI.Model.IScadApiBlockBuilder.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadBlockBuilderHelper_TryClear_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockBuilder__CAMAPI_ResultStatus_TResultStatus__"></a> TryClear\(ComWrapper<IScadApiBlockBuilder\>, out TResultStatus\)

Clear and return the native status.

```csharp
public static void TryClear(this ComWrapper<IScadApiBlockBuilder> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockBuilder](SCADAPI.Model.IScadApiBlockBuilder.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadBlockBuilderHelper_TryGetCount_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockBuilder__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetCount\(ComWrapper<IScadApiBlockBuilder\>, out TResultStatus\)

GetCount and return the native status.

```csharp
public static int TryGetCount(this ComWrapper<IScadApiBlockBuilder> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockBuilder](SCADAPI.Model.IScadApiBlockBuilder.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadBlockBuilderHelper_TryGetObjectId_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiBlockBuilder__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetObjectId\(ComWrapper<IScadApiBlockBuilder\>, int, out TResultStatus\)

GetObjectId and return the native status.

```csharp
public static long TryGetObjectId(this ComWrapper<IScadApiBlockBuilder> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockBuilder](SCADAPI.Model.IScadApiBlockBuilder.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

