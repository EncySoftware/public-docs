# <a id="CADAPI_DotnetHelper_FeatureHelper"></a> Class FeatureHelper

Namespace: [CADAPI.DotnetHelper](CADAPI.DotnetHelper.md)  
Assembly: CADAPI.DotnetHelper.dll  

Helper extensions for [ICadApiFeature](CADAPI.Feature.ICadApiFeature.md).

```csharp
public static class FeatureHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FeatureHelper](CADAPI.DotnetHelper.FeatureHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CADAPI_DotnetHelper_FeatureHelper_AsChamfer_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiFeature__"></a> AsChamfer\(ComWrapper<ICadApiFeature\>\)

QI-cast to [ICadApiChamferFeature](CADAPI.Feature.ICadApiChamferFeature.md); null if not a chamfer.

```csharp
public static ComWrapper<ICadApiChamferFeature> AsChamfer(this ComWrapper<ICadApiFeature> featCom)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFeature](CADAPI.Feature.ICadApiFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiChamferFeature](CADAPI.Feature.ICadApiChamferFeature.md)\>

### <a id="CADAPI_DotnetHelper_FeatureHelper_AsDraft_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiFeature__"></a> AsDraft\(ComWrapper<ICadApiFeature\>\)

QI-cast to [ICadApiDraftFeature](CADAPI.Feature.ICadApiDraftFeature.md); null if not a draft.

```csharp
public static ComWrapper<ICadApiDraftFeature> AsDraft(this ComWrapper<ICadApiFeature> featCom)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFeature](CADAPI.Feature.ICadApiFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiDraftFeature](CADAPI.Feature.ICadApiDraftFeature.md)\>

### <a id="CADAPI_DotnetHelper_FeatureHelper_AsExtrude_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiFeature__"></a> AsExtrude\(ComWrapper<ICadApiFeature\>\)

QI-cast to [ICadApiExtrudeFeature](CADAPI.Feature.ICadApiExtrudeFeature.md); null if not an extrude.

```csharp
public static ComWrapper<ICadApiExtrudeFeature> AsExtrude(this ComWrapper<ICadApiFeature> featCom)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFeature](CADAPI.Feature.ICadApiFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiExtrudeFeature](CADAPI.Feature.ICadApiExtrudeFeature.md)\>

### <a id="CADAPI_DotnetHelper_FeatureHelper_AsFillet_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiFeature__"></a> AsFillet\(ComWrapper<ICadApiFeature\>\)

QI-cast to [ICadApiFilletFeature](CADAPI.Feature.ICadApiFilletFeature.md); null if not a fillet.

```csharp
public static ComWrapper<ICadApiFilletFeature> AsFillet(this ComWrapper<ICadApiFeature> featCom)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFeature](CADAPI.Feature.ICadApiFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFilletFeature](CADAPI.Feature.ICadApiFilletFeature.md)\>

### <a id="CADAPI_DotnetHelper_FeatureHelper_AsRevolve_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiFeature__"></a> AsRevolve\(ComWrapper<ICadApiFeature\>\)

QI-cast to [ICadApiRevolveFeature](CADAPI.Feature.ICadApiRevolveFeature.md); null if not a revolve.

```csharp
public static ComWrapper<ICadApiRevolveFeature> AsRevolve(this ComWrapper<ICadApiFeature> featCom)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFeature](CADAPI.Feature.ICadApiFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiRevolveFeature](CADAPI.Feature.ICadApiRevolveFeature.md)\>

### <a id="CADAPI_DotnetHelper_FeatureHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiFeature__"></a> Caption\(ComWrapper<ICadApiFeature\>\)

Human-readable caption shown in the feature tree.

```csharp
public static string Caption(this ComWrapper<ICadApiFeature> featCom)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFeature](CADAPI.Feature.ICadApiFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_DotnetHelper_FeatureHelper_Face_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiFeature__System_Int32_"></a> Face\(ComWrapper<ICadApiFeature\>, int\)

Get a topology face attributed to this feature by zero-based index.

```csharp
public static ComWrapper<ICadApiFace> Face(this ComWrapper<ICadApiFeature> featCom, int index)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFeature](CADAPI.Feature.ICadApiFeature.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFace](CADAPI.Body.ICadApiFace.md)\>

### <a id="CADAPI_DotnetHelper_FeatureHelper_FaceCount_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiFeature__"></a> FaceCount\(ComWrapper<ICadApiFeature\>\)

Number of topology faces attributed to this feature.

```csharp
public static int FaceCount(this ComWrapper<ICadApiFeature> featCom)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFeature](CADAPI.Feature.ICadApiFeature.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADAPI_DotnetHelper_FeatureHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiFeature__"></a> Id\(ComWrapper<ICadApiFeature\>\)

Stable string handle inside the feature tree (e.g. "E1", "S1").

```csharp
public static string Id(this ComWrapper<ICadApiFeature> featCom)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFeature](CADAPI.Feature.ICadApiFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_DotnetHelper_FeatureHelper_IsValid_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiFeature__"></a> IsValid\(ComWrapper<ICadApiFeature\>\)

Whether GeCAD built the feature on the last rebuild. Fillet, chamfer and
draft are rebuilt only on <code>Save</code>, so read it after Save.

```csharp
public static bool IsValid(this ComWrapper<ICadApiFeature> featCom)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFeature](CADAPI.Feature.ICadApiFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CADAPI_DotnetHelper_FeatureHelper_SetCaption_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiFeature__System_String_"></a> SetCaption\(ComWrapper<ICadApiFeature\>, string\)

Rename the feature; its Id is unaffected. Pass an empty string to clear
the stored caption and fall back to the Id-derived name (e.g. "#E1").
Call <code>Save</code> on the owning model to persist the new caption.

```csharp
public static void SetCaption(this ComWrapper<ICadApiFeature> featCom, string caption)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFeature](CADAPI.Feature.ICadApiFeature.md)\>

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_DotnetHelper_FeatureHelper_TypeId_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiFeature__"></a> TypeId\(ComWrapper<ICadApiFeature\>\)

GeCAD-side type identifier (e.g. "#GeCAD.Extrude", "#GeCAD.Sketch").

```csharp
public static string TypeId(this ComWrapper<ICadApiFeature> featCom)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFeature](CADAPI.Feature.ICadApiFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

