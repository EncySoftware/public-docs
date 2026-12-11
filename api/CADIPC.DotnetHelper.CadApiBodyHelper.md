# <a id="CADIPC_DotnetHelper_CadApiBodyHelper"></a> Class CadApiBodyHelper

Namespace: [CADIPC.DotnetHelper](CADIPC.DotnetHelper.md)  
Assembly: CADIPC.DotnetHelper.dll  

Helper extensions for [ICadIpcBody](CADIPC.Body.ICadIpcBody.md).

```csharp
public static class CadApiBodyHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CadApiBodyHelper](CADIPC.DotnetHelper.CadApiBodyHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CADIPC_DotnetHelper_CadApiBodyHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Body_ICadIpcBody__"></a> Caption\(ComWrapper<ICadIpcBody\>\)

Human-readable caption shown in the feature tree.

```csharp
public static string Caption(this ComWrapper<ICadIpcBody> bodyCom)
```

#### Parameters

`bodyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcBody](CADIPC.Body.ICadIpcBody.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_DotnetHelper_CadApiBodyHelper_EdgeCount_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Body_ICadIpcBody__"></a> EdgeCount\(ComWrapper<ICadIpcBody\>\)

Number of edges in this body's topology.

```csharp
public static int EdgeCount(this ComWrapper<ICadIpcBody> bodyCom)
```

#### Parameters

`bodyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcBody](CADIPC.Body.ICadIpcBody.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADIPC_DotnetHelper_CadApiBodyHelper_EdgeId_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Body_ICadIpcBody__System_Int32_"></a> EdgeId\(ComWrapper<ICadIpcBody\>, int\)

Stable string handle of the edge at the given zero-based index. Pass
into <code>ICadIpcModel.AddFillet</code>/<code>AddChamfer</code>.

```csharp
public static string EdgeId(this ComWrapper<ICadIpcBody> bodyCom, int index)
```

#### Parameters

`bodyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcBody](CADIPC.Body.ICadIpcBody.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_DotnetHelper_CadApiBodyHelper_FaceCount_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Body_ICadIpcBody__"></a> FaceCount\(ComWrapper<ICadIpcBody\>\)

Number of faces in this body's topology.

```csharp
public static int FaceCount(this ComWrapper<ICadIpcBody> bodyCom)
```

#### Parameters

`bodyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcBody](CADIPC.Body.ICadIpcBody.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADIPC_DotnetHelper_CadApiBodyHelper_FaceId_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Body_ICadIpcBody__System_Int32_"></a> FaceId\(ComWrapper<ICadIpcBody\>, int\)

Stable string handle of the face at the given zero-based index. Pass
into <code>ICadIpcModel.AddDraft</code>.

```csharp
public static string FaceId(this ComWrapper<ICadIpcBody> bodyCom, int index)
```

#### Parameters

`bodyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcBody](CADIPC.Body.ICadIpcBody.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_DotnetHelper_CadApiBodyHelper_GetBoxMax_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Body_ICadIpcBody__"></a> GetBoxMax\(ComWrapper<ICadIpcBody\>\)

Maximum corner of the body's axis-aligned bounding box.

```csharp
public static TST3DPoint GetBoxMax(this ComWrapper<ICadIpcBody> bodyCom)
```

#### Parameters

`bodyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcBody](CADIPC.Body.ICadIpcBody.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CADIPC_DotnetHelper_CadApiBodyHelper_GetBoxMin_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Body_ICadIpcBody__"></a> GetBoxMin\(ComWrapper<ICadIpcBody\>\)

Minimum corner of the body's axis-aligned bounding box.

```csharp
public static TST3DPoint GetBoxMin(this ComWrapper<ICadIpcBody> bodyCom)
```

#### Parameters

`bodyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcBody](CADIPC.Body.ICadIpcBody.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CADIPC_DotnetHelper_CadApiBodyHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Body_ICadIpcBody__"></a> Id\(ComWrapper<ICadIpcBody\>\)

Stable string handle of this body inside the model (e.g. "#[Body](CADIPC.Body.md)(E1)").

```csharp
public static string Id(this ComWrapper<ICadIpcBody> bodyCom)
```

#### Parameters

`bodyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcBody](CADIPC.Body.ICadIpcBody.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_DotnetHelper_CadApiBodyHelper_IsSolid_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Body_ICadIpcBody__"></a> IsSolid\(ComWrapper<ICadIpcBody\>\)

True if this body is a closed solid; false for an open shell.

```csharp
public static bool IsSolid(this ComWrapper<ICadIpcBody> bodyCom)
```

#### Parameters

`bodyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcBody](CADIPC.Body.ICadIpcBody.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

