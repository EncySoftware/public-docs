# <a id="CADIPC_DotnetHelper_CadApiFilletFeatureHelper"></a> Class CadApiFilletFeatureHelper

Namespace: [CADIPC.DotnetHelper](CADIPC.DotnetHelper.md)  
Assembly: CADIPC.DotnetHelper.dll  

Helper extensions for [ICadIpcFilletFeature](CADIPC.Feature.ICadIpcFilletFeature.md).

```csharp
public static class CadApiFilletFeatureHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CadApiFilletFeatureHelper](CADIPC.DotnetHelper.CadApiFilletFeatureHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CADIPC_DotnetHelper_CadApiFilletFeatureHelper_AsFeature_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcFilletFeature__"></a> AsFeature\(ComWrapper<ICadIpcFilletFeature\>\)

Cast through IPC to [ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md).

```csharp
public static ComWrapper<ICadIpcFeature> AsFeature(this ComWrapper<ICadIpcFilletFeature> filletCom)
```

#### Parameters

`filletCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFilletFeature](CADIPC.Feature.ICadIpcFilletFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md)\>

### <a id="CADIPC_DotnetHelper_CadApiFilletFeatureHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcFilletFeature__"></a> Caption\(ComWrapper<ICadIpcFilletFeature\>\)

Human-readable caption shown in the feature tree.

```csharp
public static string Caption(this ComWrapper<ICadIpcFilletFeature> filletCom)
```

#### Parameters

`filletCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFilletFeature](CADIPC.Feature.ICadIpcFilletFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_DotnetHelper_CadApiFilletFeatureHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcFilletFeature__"></a> Id\(ComWrapper<ICadIpcFilletFeature\>\)

Stable string handle identifying this feature inside the feature tree.

```csharp
public static string Id(this ComWrapper<ICadIpcFilletFeature> filletCom)
```

#### Parameters

`filletCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFilletFeature](CADIPC.Feature.ICadIpcFilletFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_DotnetHelper_CadApiFilletFeatureHelper_Radius_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcFilletFeature__"></a> Radius\(ComWrapper<ICadIpcFilletFeature\>\)

Fillet radius in model length units.

```csharp
public static double Radius(this ComWrapper<ICadIpcFilletFeature> filletCom)
```

#### Parameters

`filletCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFilletFeature](CADIPC.Feature.ICadIpcFilletFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_DotnetHelper_CadApiFilletFeatureHelper_SetRadius_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcFilletFeature__System_Double_"></a> SetRadius\(ComWrapper<ICadIpcFilletFeature\>, double\)

Set the fillet radius. Call <code>Save</code> on the owning model to materialise.

```csharp
public static void SetRadius(this ComWrapper<ICadIpcFilletFeature> filletCom, double value)
```

#### Parameters

`filletCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFilletFeature](CADIPC.Feature.ICadIpcFilletFeature.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_DotnetHelper_CadApiFilletFeatureHelper_TypeId_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcFilletFeature__"></a> TypeId\(ComWrapper<ICadIpcFilletFeature\>\)

GeCAD-side type identifier (e.g. "#GeCAD.Fillet").

```csharp
public static string TypeId(this ComWrapper<ICadIpcFilletFeature> filletCom)
```

#### Parameters

`filletCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFilletFeature](CADIPC.Feature.ICadIpcFilletFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

