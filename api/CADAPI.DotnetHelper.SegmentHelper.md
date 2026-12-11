# <a id="CADAPI_DotnetHelper_SegmentHelper"></a> Class SegmentHelper

Namespace: [CADAPI.DotnetHelper](CADAPI.DotnetHelper.md)  
Assembly: CADAPI.DotnetHelper.dll  

```csharp
public static class SegmentHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SegmentHelper](CADAPI.DotnetHelper.SegmentHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CADAPI_DotnetHelper_SegmentHelper_AsArc_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSegment__"></a> AsArc\(ComWrapper<ICadApiSegment\>\)

```csharp
public static ComWrapper<ICadApiArc> AsArc(this ComWrapper<ICadApiSegment> segCom)
```

#### Parameters

`segCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSegment](CADAPI.Model.ICadApiSegment.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiArc](CADAPI.Model.ICadApiArc.md)\>

### <a id="CADAPI_DotnetHelper_SegmentHelper_AsLine_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSegment__"></a> AsLine\(ComWrapper<ICadApiSegment\>\)

```csharp
public static ComWrapper<ICadApiLine> AsLine(this ComWrapper<ICadApiSegment> segCom)
```

#### Parameters

`segCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSegment](CADAPI.Model.ICadApiSegment.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiLine](CADAPI.Model.ICadApiLine.md)\>

### <a id="CADAPI_DotnetHelper_SegmentHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Model_ICadApiSegment__"></a> Id\(ComWrapper<ICadApiSegment\>\)

```csharp
public static string Id(this ComWrapper<ICadApiSegment> segCom)
```

#### Parameters

`segCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiSegment](CADAPI.Model.ICadApiSegment.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

