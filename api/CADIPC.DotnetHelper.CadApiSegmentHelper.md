# <a id="CADIPC_DotnetHelper_CadApiSegmentHelper"></a> Class CadApiSegmentHelper

Namespace: [CADIPC.DotnetHelper](CADIPC.DotnetHelper.md)  
Assembly: CADIPC.DotnetHelper.dll  

Read sketch segment properties through IPC.

```csharp
public static class CadApiSegmentHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CadApiSegmentHelper](CADIPC.DotnetHelper.CadApiSegmentHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CADIPC_DotnetHelper_CadApiSegmentHelper_AsArc_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSegment__"></a> AsArc\(ComWrapper<ICadIpcSegment\>\)

Return the typed primitive, or a null wrapper if it has a different type.

```csharp
public static ComWrapper<ICadIpcArc> AsArc(this ComWrapper<ICadIpcSegment> segment)
```

#### Parameters

`segment` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSegment](CADIPC.Model.ICadIpcSegment.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcArc](CADIPC.Model.ICadIpcArc.md)\>

### <a id="CADIPC_DotnetHelper_CadApiSegmentHelper_AsLine_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSegment__"></a> AsLine\(ComWrapper<ICadIpcSegment\>\)

Return the typed primitive, or a null wrapper if it has a different type.

```csharp
public static ComWrapper<ICadIpcLine> AsLine(this ComWrapper<ICadIpcSegment> segment)
```

#### Parameters

`segment` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSegment](CADIPC.Model.ICadIpcSegment.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcLine](CADIPC.Model.ICadIpcLine.md)\>

### <a id="CADIPC_DotnetHelper_CadApiSegmentHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Model_ICadIpcSegment__"></a> Id\(ComWrapper<ICadIpcSegment\>\)

Read Id.

```csharp
public static string Id(this ComWrapper<ICadIpcSegment> primitive)
```

#### Parameters

`primitive` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcSegment](CADIPC.Model.ICadIpcSegment.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

