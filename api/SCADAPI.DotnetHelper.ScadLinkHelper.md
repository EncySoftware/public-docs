# <a id="SCADAPI_DotnetHelper_ScadLinkHelper"></a> Class ScadLinkHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Reads of a snapshot of a native user link.

```csharp
public static class ScadLinkHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadLinkHelper](SCADAPI.DotnetHelper.ScadLinkHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadLinkHelper_GetFirstId_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLink__"></a> GetFirstId\(ComWrapper<IScadApiLink\>\)

The ID of the first plane object of the link.

```csharp
public static long GetFirstId(this ComWrapper<IScadApiLink> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadLinkHelper_GetFirstPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLink__"></a> GetFirstPoint\(ComWrapper<IScadApiLink\>\)

The point of the first object, 0 for the whole object.

```csharp
public static int GetFirstPoint(this ComWrapper<IScadApiLink> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadLinkHelper_GetId_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLink__"></a> GetId\(ComWrapper<IScadApiLink\>\)

The drawing-local ID of the link; FindLink and DeleteLink of the plane take it.

```csharp
public static long GetId(this ComWrapper<IScadApiLink> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadLinkHelper_GetKind_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLink__"></a> GetKind\(ComWrapper<IScadApiLink\>\)

The kind of the link.

```csharp
public static TScadApiLinkKind GetKind(this ComWrapper<IScadApiLink> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

#### Returns

 [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

### <a id="SCADAPI_DotnetHelper_ScadLinkHelper_GetSecondId_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLink__"></a> GetSecondId\(ComWrapper<IScadApiLink\>\)

The ID of the second plane object of the link, -1 for a lock.

```csharp
public static long GetSecondId(this ComWrapper<IScadApiLink> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadLinkHelper_GetSecondPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLink__"></a> GetSecondPoint\(ComWrapper<IScadApiLink\>\)

The point of the second object, 0 for the whole object.

```csharp
public static int GetSecondPoint(this ComWrapper<IScadApiLink> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadLinkHelper_TryGetFirstId_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLink__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFirstId\(ComWrapper<IScadApiLink\>, out TResultStatus\)

GetFirstId and return the native status.

```csharp
public static long TryGetFirstId(this ComWrapper<IScadApiLink> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadLinkHelper_TryGetFirstPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLink__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFirstPoint\(ComWrapper<IScadApiLink\>, out TResultStatus\)

GetFirstPoint and return the native status.

```csharp
public static int TryGetFirstPoint(this ComWrapper<IScadApiLink> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadLinkHelper_TryGetId_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLink__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetId\(ComWrapper<IScadApiLink\>, out TResultStatus\)

GetId and return the native status.

```csharp
public static long TryGetId(this ComWrapper<IScadApiLink> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadLinkHelper_TryGetKind_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLink__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetKind\(ComWrapper<IScadApiLink\>, out TResultStatus\)

GetKind and return the native status.

```csharp
public static TScadApiLinkKind TryGetKind(this ComWrapper<IScadApiLink> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

### <a id="SCADAPI_DotnetHelper_ScadLinkHelper_TryGetSecondId_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLink__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSecondId\(ComWrapper<IScadApiLink\>, out TResultStatus\)

GetSecondId and return the native status.

```csharp
public static long TryGetSecondId(this ComWrapper<IScadApiLink> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadLinkHelper_TryGetSecondPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLink__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSecondPoint\(ComWrapper<IScadApiLink\>, out TResultStatus\)

GetSecondPoint and return the native status.

```csharp
public static int TryGetSecondPoint(this ComWrapper<IScadApiLink> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLink](SCADAPI.Model.IScadApiLink.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

