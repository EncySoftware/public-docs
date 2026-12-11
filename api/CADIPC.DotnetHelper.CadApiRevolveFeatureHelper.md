# <a id="CADIPC_DotnetHelper_CadApiRevolveFeatureHelper"></a> Class CadApiRevolveFeatureHelper

Namespace: [CADIPC.DotnetHelper](CADIPC.DotnetHelper.md)  
Assembly: CADIPC.DotnetHelper.dll  

Helper extensions for [ICadIpcRevolveFeature](CADIPC.Feature.ICadIpcRevolveFeature.md).

```csharp
public static class CadApiRevolveFeatureHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CadApiRevolveFeatureHelper](CADIPC.DotnetHelper.CadApiRevolveFeatureHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CADIPC_DotnetHelper_CadApiRevolveFeatureHelper_AsFeature_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcRevolveFeature__"></a> AsFeature\(ComWrapper<ICadIpcRevolveFeature\>\)

Cast through IPC to [ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md).

```csharp
public static ComWrapper<ICadIpcFeature> AsFeature(this ComWrapper<ICadIpcRevolveFeature> revCom)
```

#### Parameters

`revCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcRevolveFeature](CADIPC.Feature.ICadIpcRevolveFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md)\>

### <a id="CADIPC_DotnetHelper_CadApiRevolveFeatureHelper_BodyId_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcRevolveFeature__"></a> BodyId\(ComWrapper<ICadIpcRevolveFeature\>\)

id of the body targeted by the boolean operation; empty for bo_New.

```csharp
public static string BodyId(this ComWrapper<ICadIpcRevolveFeature> revCom)
```

#### Parameters

`revCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcRevolveFeature](CADIPC.Feature.ICadIpcRevolveFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_DotnetHelper_CadApiRevolveFeatureHelper_GetAngle_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcRevolveFeature__"></a> GetAngle\(ComWrapper<ICadIpcRevolveFeature\>\)

Revolution angle in degrees.

```csharp
public static double GetAngle(this ComWrapper<ICadIpcRevolveFeature> revCom)
```

#### Parameters

`revCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcRevolveFeature](CADIPC.Feature.ICadIpcRevolveFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_DotnetHelper_CadApiRevolveFeatureHelper_GetAxisDirection_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcRevolveFeature__"></a> GetAxisDirection\(ComWrapper<ICadIpcRevolveFeature\>\)

Direction vector of the rotation axis (not necessarily normalised).

```csharp
public static TST3DPoint GetAxisDirection(this ComWrapper<ICadIpcRevolveFeature> revCom)
```

#### Parameters

`revCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcRevolveFeature](CADIPC.Feature.ICadIpcRevolveFeature.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CADIPC_DotnetHelper_CadApiRevolveFeatureHelper_GetAxisPoint_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcRevolveFeature__"></a> GetAxisPoint\(ComWrapper<ICadIpcRevolveFeature\>\)

A point lying on the rotation axis, in model coordinates.

```csharp
public static TST3DPoint GetAxisPoint(this ComWrapper<ICadIpcRevolveFeature> revCom)
```

#### Parameters

`revCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcRevolveFeature](CADIPC.Feature.ICadIpcRevolveFeature.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CADIPC_DotnetHelper_CadApiRevolveFeatureHelper_Operation_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcRevolveFeature__"></a> Operation\(ComWrapper<ICadIpcRevolveFeature\>\)

Boolean operation applied against existing bodies on Save.

```csharp
public static TCadIpcBooleanOperation Operation(this ComWrapper<ICadIpcRevolveFeature> revCom)
```

#### Parameters

`revCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcRevolveFeature](CADIPC.Feature.ICadIpcRevolveFeature.md)\>

#### Returns

 [TCadIpcBooleanOperation](CADIPC.Feature.TCadIpcBooleanOperation.md)

### <a id="CADIPC_DotnetHelper_CadApiRevolveFeatureHelper_SetAngle_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcRevolveFeature__System_Double_"></a> SetAngle\(ComWrapper<ICadIpcRevolveFeature\>, double\)

Set the revolution angle in degrees.

```csharp
public static void SetAngle(this ComWrapper<ICadIpcRevolveFeature> revCom, double angle)
```

#### Parameters

`revCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcRevolveFeature](CADIPC.Feature.ICadIpcRevolveFeature.md)\>

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_DotnetHelper_CadApiRevolveFeatureHelper_SetAxisDirection_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcRevolveFeature__System_Double_System_Double_System_Double_"></a> SetAxisDirection\(ComWrapper<ICadIpcRevolveFeature\>, double, double, double\)

Set the direction vector of the rotation axis. Must not be a zero vector.
Call <code>Save</code> on the owning model to materialise the body change.

```csharp
public static void SetAxisDirection(this ComWrapper<ICadIpcRevolveFeature> revCom, double x, double y, double z)
```

#### Parameters

`revCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcRevolveFeature](CADIPC.Feature.ICadIpcRevolveFeature.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`z` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_DotnetHelper_CadApiRevolveFeatureHelper_SetAxisPoint_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcRevolveFeature__System_Double_System_Double_System_Double_"></a> SetAxisPoint\(ComWrapper<ICadIpcRevolveFeature\>, double, double, double\)

Move the rotation axis so that it passes through the given point.
Call <code>Save</code> on the owning model to materialise the body change.

```csharp
public static void SetAxisPoint(this ComWrapper<ICadIpcRevolveFeature> revCom, double x, double y, double z)
```

#### Parameters

`revCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcRevolveFeature](CADIPC.Feature.ICadIpcRevolveFeature.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`z` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_DotnetHelper_CadApiRevolveFeatureHelper_SetBodyId_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcRevolveFeature__System_String_"></a> SetBodyId\(ComWrapper<ICadIpcRevolveFeature\>, string\)

Set the body targeted by the boolean operation.

```csharp
public static void SetBodyId(this ComWrapper<ICadIpcRevolveFeature> revCom, string value)
```

#### Parameters

`revCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcRevolveFeature](CADIPC.Feature.ICadIpcRevolveFeature.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_DotnetHelper_CadApiRevolveFeatureHelper_SetOperation_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcRevolveFeature__CADIPC_Feature_TCadIpcBooleanOperation_"></a> SetOperation\(ComWrapper<ICadIpcRevolveFeature\>, TCadIpcBooleanOperation\)

Set boolean operation. Call Save on the owning model to materialise the body.

```csharp
public static void SetOperation(this ComWrapper<ICadIpcRevolveFeature> revCom, TCadIpcBooleanOperation value)
```

#### Parameters

`revCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcRevolveFeature](CADIPC.Feature.ICadIpcRevolveFeature.md)\>

`value` [TCadIpcBooleanOperation](CADIPC.Feature.TCadIpcBooleanOperation.md)

