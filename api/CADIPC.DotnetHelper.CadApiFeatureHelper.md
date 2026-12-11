# <a id="CADIPC_DotnetHelper_CadApiFeatureHelper"></a> Class CadApiFeatureHelper

Namespace: [CADIPC.DotnetHelper](CADIPC.DotnetHelper.md)  
Assembly: CADIPC.DotnetHelper.dll  

Helper extensions for [ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md).

```csharp
public static class CadApiFeatureHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CadApiFeatureHelper](CADIPC.DotnetHelper.CadApiFeatureHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CADIPC_DotnetHelper_CadApiFeatureHelper_AsChamfer_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcFeature__"></a> AsChamfer\(ComWrapper<ICadIpcFeature\>\)

Cast through IPC to [ICadIpcChamferFeature](CADIPC.Feature.ICadIpcChamferFeature.md); null if not a chamfer.

```csharp
public static ComWrapper<ICadIpcChamferFeature> AsChamfer(this ComWrapper<ICadIpcFeature> featCom)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcChamferFeature](CADIPC.Feature.ICadIpcChamferFeature.md)\>

### <a id="CADIPC_DotnetHelper_CadApiFeatureHelper_AsDraft_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcFeature__"></a> AsDraft\(ComWrapper<ICadIpcFeature\>\)

Cast through IPC to [ICadIpcDraftFeature](CADIPC.Feature.ICadIpcDraftFeature.md); null if not a draft.

```csharp
public static ComWrapper<ICadIpcDraftFeature> AsDraft(this ComWrapper<ICadIpcFeature> featCom)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcDraftFeature](CADIPC.Feature.ICadIpcDraftFeature.md)\>

### <a id="CADIPC_DotnetHelper_CadApiFeatureHelper_AsExtrude_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcFeature__"></a> AsExtrude\(ComWrapper<ICadIpcFeature\>\)

Cast through IPC to [ICadIpcExtrudeFeature](CADIPC.Feature.ICadIpcExtrudeFeature.md); null if not an extrude.

```csharp
public static ComWrapper<ICadIpcExtrudeFeature> AsExtrude(this ComWrapper<ICadIpcFeature> featCom)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcExtrudeFeature](CADIPC.Feature.ICadIpcExtrudeFeature.md)\>

### <a id="CADIPC_DotnetHelper_CadApiFeatureHelper_AsFillet_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcFeature__"></a> AsFillet\(ComWrapper<ICadIpcFeature\>\)

Cast through IPC to [ICadIpcFilletFeature](CADIPC.Feature.ICadIpcFilletFeature.md); null if not a fillet.

```csharp
public static ComWrapper<ICadIpcFilletFeature> AsFillet(this ComWrapper<ICadIpcFeature> featCom)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFilletFeature](CADIPC.Feature.ICadIpcFilletFeature.md)\>

### <a id="CADIPC_DotnetHelper_CadApiFeatureHelper_AsRevolve_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcFeature__"></a> AsRevolve\(ComWrapper<ICadIpcFeature\>\)

Cast through IPC to [ICadIpcRevolveFeature](CADIPC.Feature.ICadIpcRevolveFeature.md); null if not a revolve.

```csharp
public static ComWrapper<ICadIpcRevolveFeature> AsRevolve(this ComWrapper<ICadIpcFeature> featCom)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcRevolveFeature](CADIPC.Feature.ICadIpcRevolveFeature.md)\>

### <a id="CADIPC_DotnetHelper_CadApiFeatureHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcFeature__"></a> Caption\(ComWrapper<ICadIpcFeature\>\)

Human-readable caption shown in the feature tree.

```csharp
public static string Caption(this ComWrapper<ICadIpcFeature> featCom)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_DotnetHelper_CadApiFeatureHelper_Face_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcFeature__System_Int32_"></a> Face\(ComWrapper<ICadIpcFeature\>, int\)

Get a topology face attributed to this feature by zero-based index.

```csharp
public static ComWrapper<ICadIpcFace> Face(this ComWrapper<ICadIpcFeature> featCom, int index)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFace](CADIPC.Body.ICadIpcFace.md)\>

### <a id="CADIPC_DotnetHelper_CadApiFeatureHelper_FaceCount_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcFeature__"></a> FaceCount\(ComWrapper<ICadIpcFeature\>\)

Number of topology faces attributed to this feature.

```csharp
public static int FaceCount(this ComWrapper<ICadIpcFeature> featCom)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADIPC_DotnetHelper_CadApiFeatureHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcFeature__"></a> Id\(ComWrapper<ICadIpcFeature\>\)

Stable string handle inside the feature tree (e.g. "E1", "S1").

```csharp
public static string Id(this ComWrapper<ICadIpcFeature> featCom)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_DotnetHelper_CadApiFeatureHelper_IsValid_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcFeature__"></a> IsValid\(ComWrapper<ICadIpcFeature\>\)

Whether GeCAD built the feature on the last rebuild. Fillet, chamfer and
draft are rebuilt only on <code>Save</code>, so read it after Save.

```csharp
public static bool IsValid(this ComWrapper<ICadIpcFeature> featCom)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CADIPC_DotnetHelper_CadApiFeatureHelper_SetCaption_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcFeature__System_String_"></a> SetCaption\(ComWrapper<ICadIpcFeature\>, string\)

Rename the feature; its Id is unaffected. Pass an empty string to clear
the stored caption and fall back to the Id-derived name (e.g. "#E1").
Call <code>Save</code> on the owning model to persist the new caption.

```csharp
public static void SetCaption(this ComWrapper<ICadIpcFeature> featCom, string caption)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md)\>

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_DotnetHelper_CadApiFeatureHelper_TypeId_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcFeature__"></a> TypeId\(ComWrapper<ICadIpcFeature\>\)

GeCAD-side type identifier (e.g. "#GeCAD.Extrude", "#GeCAD.Sketch").

```csharp
public static string TypeId(this ComWrapper<ICadIpcFeature> featCom)
```

#### Parameters

`featCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

