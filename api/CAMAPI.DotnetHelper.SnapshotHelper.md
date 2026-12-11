# <a id="CAMAPI_DotnetHelper_SnapshotHelper"></a> Class SnapshotHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiSnapshot](CAMAPI.Snapshot.ICamApiSnapshot.md)

```csharp
public static class SnapshotHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SnapshotHelper](CAMAPI.DotnetHelper.SnapshotHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_SnapshotHelper_CreationTime_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Snapshot_ICamApiSnapshot__"></a> CreationTime\(ComWrapper<ICamApiSnapshot\>\)

Creation time of snapshot

```csharp
public static _FILETIME CreationTime(this ComWrapper<ICamApiSnapshot> snapshotCom)
```

#### Parameters

`snapshotCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSnapshot](CAMAPI.Snapshot.ICamApiSnapshot.md)\>

#### Returns

 [\_FILETIME](CAMAPI.Snapshot._FILETIME.md)

### <a id="CAMAPI_DotnetHelper_SnapshotHelper_IsAuto_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Snapshot_ICamApiSnapshot__"></a> IsAuto\(ComWrapper<ICamApiSnapshot\>\)

[Snapshot](CAMAPI.Snapshot.md) is made automatically or manually by user

```csharp
public static bool IsAuto(this ComWrapper<ICamApiSnapshot> snapshotCom)
```

#### Parameters

`snapshotCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSnapshot](CAMAPI.Snapshot.ICamApiSnapshot.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

