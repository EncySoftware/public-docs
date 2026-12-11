# <a id="CADIPC_DotnetHelper_CadApiDraftFeatureHelper"></a> Class CadApiDraftFeatureHelper

Namespace: [CADIPC.DotnetHelper](CADIPC.DotnetHelper.md)  
Assembly: CADIPC.DotnetHelper.dll  

Helper extensions for [ICadIpcDraftFeature](CADIPC.Feature.ICadIpcDraftFeature.md).

```csharp
public static class CadApiDraftFeatureHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CadApiDraftFeatureHelper](CADIPC.DotnetHelper.CadApiDraftFeatureHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CADIPC_DotnetHelper_CadApiDraftFeatureHelper_Angle_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcDraftFeature__"></a> Angle\(ComWrapper<ICadIpcDraftFeature\>\)

Draft angle in degrees.

```csharp
public static double Angle(this ComWrapper<ICadIpcDraftFeature> draftCom)
```

#### Parameters

`draftCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcDraftFeature](CADIPC.Feature.ICadIpcDraftFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_DotnetHelper_CadApiDraftFeatureHelper_AsFeature_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcDraftFeature__"></a> AsFeature\(ComWrapper<ICadIpcDraftFeature\>\)

Cast through IPC to [ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md).

```csharp
public static ComWrapper<ICadIpcFeature> AsFeature(this ComWrapper<ICadIpcDraftFeature> draftCom)
```

#### Parameters

`draftCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcDraftFeature](CADIPC.Feature.ICadIpcDraftFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md)\>

### <a id="CADIPC_DotnetHelper_CadApiDraftFeatureHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcDraftFeature__"></a> Caption\(ComWrapper<ICadIpcDraftFeature\>\)

Human-readable caption shown in the feature tree.

```csharp
public static string Caption(this ComWrapper<ICadIpcDraftFeature> draftCom)
```

#### Parameters

`draftCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcDraftFeature](CADIPC.Feature.ICadIpcDraftFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_DotnetHelper_CadApiDraftFeatureHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcDraftFeature__"></a> Id\(ComWrapper<ICadIpcDraftFeature\>\)

Stable string handle identifying this feature inside the feature tree.

```csharp
public static string Id(this ComWrapper<ICadIpcDraftFeature> draftCom)
```

#### Parameters

`draftCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcDraftFeature](CADIPC.Feature.ICadIpcDraftFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_DotnetHelper_CadApiDraftFeatureHelper_SetAngle_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcDraftFeature__System_Double_"></a> SetAngle\(ComWrapper<ICadIpcDraftFeature\>, double\)

Set the draft angle in degrees. Call <code>Save</code> on the owning model to materialise.

```csharp
public static void SetAngle(this ComWrapper<ICadIpcDraftFeature> draftCom, double value)
```

#### Parameters

`draftCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcDraftFeature](CADIPC.Feature.ICadIpcDraftFeature.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_DotnetHelper_CadApiDraftFeatureHelper_TypeId_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcDraftFeature__"></a> TypeId\(ComWrapper<ICadIpcDraftFeature\>\)

GeCAD-side type identifier (e.g. "#GeCAD.Draft").

```csharp
public static string TypeId(this ComWrapper<ICadIpcDraftFeature> draftCom)
```

#### Parameters

`draftCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcDraftFeature](CADIPC.Feature.ICadIpcDraftFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

