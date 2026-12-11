# <a id="CADAPI_DotnetHelper_BodyHelper"></a> Class BodyHelper

Namespace: [CADAPI.DotnetHelper](CADAPI.DotnetHelper.md)  
Assembly: CADAPI.DotnetHelper.dll  

Helper extensions for [ICadApiBody](CADAPI.Body.ICadApiBody.md).

```csharp
public static class BodyHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[BodyHelper](CADAPI.DotnetHelper.BodyHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CADAPI_DotnetHelper_BodyHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Body_ICadApiBody__"></a> Caption\(ComWrapper<ICadApiBody\>\)

Human-readable caption shown in the feature tree (e.g. <code>"#Part_1"</code>).

```csharp
public static string Caption(this ComWrapper<ICadApiBody> bodyCom)
```

#### Parameters

`bodyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiBody](CADAPI.Body.ICadApiBody.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_DotnetHelper_BodyHelper_EdgeCount_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Body_ICadApiBody__"></a> EdgeCount\(ComWrapper<ICadApiBody\>\)

Number of topology edges in the body.

```csharp
public static int EdgeCount(this ComWrapper<ICadApiBody> bodyCom)
```

#### Parameters

`bodyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiBody](CADAPI.Body.ICadApiBody.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADAPI_DotnetHelper_BodyHelper_EdgeId_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Body_ICadApiBody__System_Int32_"></a> EdgeId\(ComWrapper<ICadApiBody\>, int\)

Stable topology ID for the edge at the zero-based index. Use it in
edge-based operations such as fillet creation.

```csharp
public static string EdgeId(this ComWrapper<ICadApiBody> bodyCom, int index)
```

#### Parameters

`bodyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiBody](CADAPI.Body.ICadApiBody.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_DotnetHelper_BodyHelper_FaceCount_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Body_ICadApiBody__"></a> FaceCount\(ComWrapper<ICadApiBody\>\)

Number of topology faces in the body.

```csharp
public static int FaceCount(this ComWrapper<ICadApiBody> bodyCom)
```

#### Parameters

`bodyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiBody](CADAPI.Body.ICadApiBody.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADAPI_DotnetHelper_BodyHelper_FaceId_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Body_ICadApiBody__System_Int32_"></a> FaceId\(ComWrapper<ICadApiBody\>, int\)

Stable topology ID for the face at the zero-based index. Use it in
face-based operations such as draft creation.

```csharp
public static string FaceId(this ComWrapper<ICadApiBody> bodyCom, int index)
```

#### Parameters

`bodyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiBody](CADAPI.Body.ICadApiBody.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_DotnetHelper_BodyHelper_GetBoxMax_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Body_ICadApiBody__"></a> GetBoxMax\(ComWrapper<ICadApiBody\>\)

Maximum corner of the axis-aligned bounding box of the body,
in the model coordinate system. Throws if the body's box is
empty (no geometry).

```csharp
public static (double X, double Y, double Z) GetBoxMax(this ComWrapper<ICadApiBody> bodyCom)
```

#### Parameters

`bodyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiBody](CADAPI.Body.ICadApiBody.md)\>

#### Returns

 \([double](https://learn.microsoft.com/dotnet/api/system.double) [X](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.double,system.double,system.double\-.x), [double](https://learn.microsoft.com/dotnet/api/system.double) [Y](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.double,system.double,system.double\-.y), [double](https://learn.microsoft.com/dotnet/api/system.double) [Z](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.double,system.double,system.double\-.z)\)

### <a id="CADAPI_DotnetHelper_BodyHelper_GetBoxMin_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Body_ICadApiBody__"></a> GetBoxMin\(ComWrapper<ICadApiBody\>\)

Minimum corner of the axis-aligned bounding box of the body,
in the model coordinate system. Throws if the body's box is
empty (no geometry).

```csharp
public static (double X, double Y, double Z) GetBoxMin(this ComWrapper<ICadApiBody> bodyCom)
```

#### Parameters

`bodyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiBody](CADAPI.Body.ICadApiBody.md)\>

#### Returns

 \([double](https://learn.microsoft.com/dotnet/api/system.double) [X](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.double,system.double,system.double\-.x), [double](https://learn.microsoft.com/dotnet/api/system.double) [Y](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.double,system.double,system.double\-.y), [double](https://learn.microsoft.com/dotnet/api/system.double) [Z](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.double,system.double,system.double\-.z)\)

### <a id="CADAPI_DotnetHelper_BodyHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Body_ICadApiBody__"></a> Id\(ComWrapper<ICadApiBody\>\)

Stable string handle of this body inside the model (e.g.
<code>"#[Body](CADAPI.Body.md)(Imp1:0)"</code>). Survives caption rename — use this
when later operations need to refer back to a specific body.

```csharp
public static string Id(this ComWrapper<ICadApiBody> bodyCom)
```

#### Parameters

`bodyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiBody](CADAPI.Body.ICadApiBody.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_DotnetHelper_BodyHelper_IsSolid_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Body_ICadApiBody__"></a> IsSolid\(ComWrapper<ICadApiBody\>\)

True if this body is a closed solid; false for an open shell.

```csharp
public static bool IsSolid(this ComWrapper<ICadApiBody> bodyCom)
```

#### Parameters

`bodyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiBody](CADAPI.Body.ICadApiBody.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

