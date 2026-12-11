# <a id="SCADIPC_DotnetHelper_ScadIpcLinkHelper"></a> Class ScadIpcLinkHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcLink](SCADIPC.Model.IScadIpcLink.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcLinkHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcLinkHelper](SCADIPC.DotnetHelper.ScadIpcLinkHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcLinkHelper_GetFirstId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLink__"></a> GetFirstId\(ComWrapper<IScadIpcLink\>\)

```csharp
public static long GetFirstId(this ComWrapper<IScadIpcLink> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinkHelper_GetFirstPoint_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLink__"></a> GetFirstPoint\(ComWrapper<IScadIpcLink\>\)

```csharp
public static int GetFirstPoint(this ComWrapper<IScadIpcLink> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinkHelper_GetId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLink__"></a> GetId\(ComWrapper<IScadIpcLink\>\)

Drawing-local ID, saved in the file as object IDs are; FindLink and DeleteLink take it.

```csharp
public static long GetId(this ComWrapper<IScadIpcLink> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinkHelper_GetKind_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLink__"></a> GetKind\(ComWrapper<IScadIpcLink\>\)

```csharp
public static TScadApiLinkKind GetKind(this ComWrapper<IScadIpcLink> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

#### Returns

 [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinkHelper_GetSecondId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLink__"></a> GetSecondId\(ComWrapper<IScadIpcLink\>\)

-1 for a lock.

```csharp
public static long GetSecondId(this ComWrapper<IScadIpcLink> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinkHelper_GetSecondPoint_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLink__"></a> GetSecondPoint\(ComWrapper<IScadIpcLink\>\)

```csharp
public static int GetSecondPoint(this ComWrapper<IScadIpcLink> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinkHelper_TryGetFirstId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLink__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFirstId\(ComWrapper<IScadIpcLink\>, out TResultStatus\)

```csharp
public static long TryGetFirstId(this ComWrapper<IScadIpcLink> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinkHelper_TryGetFirstPoint_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLink__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFirstPoint\(ComWrapper<IScadIpcLink\>, out TResultStatus\)

```csharp
public static int TryGetFirstPoint(this ComWrapper<IScadIpcLink> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinkHelper_TryGetId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLink__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetId\(ComWrapper<IScadIpcLink\>, out TResultStatus\)

```csharp
public static long TryGetId(this ComWrapper<IScadIpcLink> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinkHelper_TryGetKind_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLink__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetKind\(ComWrapper<IScadIpcLink\>, out TResultStatus\)

```csharp
public static TScadApiLinkKind TryGetKind(this ComWrapper<IScadIpcLink> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinkHelper_TryGetSecondId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLink__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSecondId\(ComWrapper<IScadIpcLink\>, out TResultStatus\)

```csharp
public static long TryGetSecondId(this ComWrapper<IScadIpcLink> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinkHelper_TryGetSecondPoint_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLink__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSecondPoint\(ComWrapper<IScadIpcLink\>, out TResultStatus\)

```csharp
public static int TryGetSecondPoint(this ComWrapper<IScadIpcLink> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

