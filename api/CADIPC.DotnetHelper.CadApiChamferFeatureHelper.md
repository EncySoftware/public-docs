# <a id="CADIPC_DotnetHelper_CadApiChamferFeatureHelper"></a> Class CadApiChamferFeatureHelper

Namespace: [CADIPC.DotnetHelper](CADIPC.DotnetHelper.md)  
Assembly: CADIPC.DotnetHelper.dll  

Helper extensions for [ICadIpcChamferFeature](CADIPC.Feature.ICadIpcChamferFeature.md).

```csharp
public static class CadApiChamferFeatureHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CadApiChamferFeatureHelper](CADIPC.DotnetHelper.CadApiChamferFeatureHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CADIPC_DotnetHelper_CadApiChamferFeatureHelper_AsFeature_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcChamferFeature__"></a> AsFeature\(ComWrapper<ICadIpcChamferFeature\>\)

Cast through IPC to [ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md).

```csharp
public static ComWrapper<ICadIpcFeature> AsFeature(this ComWrapper<ICadIpcChamferFeature> chamferCom)
```

#### Parameters

`chamferCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcChamferFeature](CADIPC.Feature.ICadIpcChamferFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md)\>

### <a id="CADIPC_DotnetHelper_CadApiChamferFeatureHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcChamferFeature__"></a> Caption\(ComWrapper<ICadIpcChamferFeature\>\)

Human-readable caption shown in the feature tree.

```csharp
public static string Caption(this ComWrapper<ICadIpcChamferFeature> chamferCom)
```

#### Parameters

`chamferCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcChamferFeature](CADIPC.Feature.ICadIpcChamferFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_DotnetHelper_CadApiChamferFeatureHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcChamferFeature__"></a> Id\(ComWrapper<ICadIpcChamferFeature\>\)

Stable string handle identifying this feature inside the feature tree.

```csharp
public static string Id(this ComWrapper<ICadIpcChamferFeature> chamferCom)
```

#### Parameters

`chamferCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcChamferFeature](CADIPC.Feature.ICadIpcChamferFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_DotnetHelper_CadApiChamferFeatureHelper_SetSize_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcChamferFeature__System_Double_"></a> SetSize\(ComWrapper<ICadIpcChamferFeature\>, double\)

Set the chamfer size. Call <code>Save</code> on the owning model to materialise.

```csharp
public static void SetSize(this ComWrapper<ICadIpcChamferFeature> chamferCom, double value)
```

#### Parameters

`chamferCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcChamferFeature](CADIPC.Feature.ICadIpcChamferFeature.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_DotnetHelper_CadApiChamferFeatureHelper_Size_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcChamferFeature__"></a> Size\(ComWrapper<ICadIpcChamferFeature\>\)

Chamfer size in model length units.

```csharp
public static double Size(this ComWrapper<ICadIpcChamferFeature> chamferCom)
```

#### Parameters

`chamferCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcChamferFeature](CADIPC.Feature.ICadIpcChamferFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_DotnetHelper_CadApiChamferFeatureHelper_TypeId_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcChamferFeature__"></a> TypeId\(ComWrapper<ICadIpcChamferFeature\>\)

GeCAD-side type identifier (e.g. "#GeCAD.Chamfer").

```csharp
public static string TypeId(this ComWrapper<ICadIpcChamferFeature> chamferCom)
```

#### Parameters

`chamferCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcChamferFeature](CADIPC.Feature.ICadIpcChamferFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

