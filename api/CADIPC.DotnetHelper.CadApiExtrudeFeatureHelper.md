# <a id="CADIPC_DotnetHelper_CadApiExtrudeFeatureHelper"></a> Class CadApiExtrudeFeatureHelper

Namespace: [CADIPC.DotnetHelper](CADIPC.DotnetHelper.md)  
Assembly: CADIPC.DotnetHelper.dll  

Helper extensions for [ICadIpcExtrudeFeature](CADIPC.Feature.ICadIpcExtrudeFeature.md).

```csharp
public static class CadApiExtrudeFeatureHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CadApiExtrudeFeatureHelper](CADIPC.DotnetHelper.CadApiExtrudeFeatureHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CADIPC_DotnetHelper_CadApiExtrudeFeatureHelper_AsFeature_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcExtrudeFeature__"></a> AsFeature\(ComWrapper<ICadIpcExtrudeFeature\>\)

Cast through IPC to [ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md).

```csharp
public static ComWrapper<ICadIpcFeature> AsFeature(this ComWrapper<ICadIpcExtrudeFeature> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcExtrudeFeature](CADIPC.Feature.ICadIpcExtrudeFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md)\>

### <a id="CADIPC_DotnetHelper_CadApiExtrudeFeatureHelper_BodyId_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcExtrudeFeature__"></a> BodyId\(ComWrapper<ICadIpcExtrudeFeature\>\)

id of the body the boolean operation is applied against (see
[Operation(ComWrapper\<ICadIpcExtrudeFeature\>)](CADIPC.DotnetHelper.CadApiExtrudeFeatureHelper.md#CADIPC_DotnetHelper_CadApiExtrudeFeatureHelper_Operation_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcExtrudeFeature__)). Empty string for bo_New.

```csharp
public static string BodyId(this ComWrapper<ICadIpcExtrudeFeature> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcExtrudeFeature](CADIPC.Feature.ICadIpcExtrudeFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_DotnetHelper_CadApiExtrudeFeatureHelper_Depth_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcExtrudeFeature__"></a> Depth\(ComWrapper<ICadIpcExtrudeFeature\>\)

Signed height of the extrusion measured from the sketch plane
along the sketch normal.

```csharp
public static double Depth(this ComWrapper<ICadIpcExtrudeFeature> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcExtrudeFeature](CADIPC.Feature.ICadIpcExtrudeFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_DotnetHelper_CadApiExtrudeFeatureHelper_Operation_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcExtrudeFeature__"></a> Operation\(ComWrapper<ICadIpcExtrudeFeature\>\)

Boolean operation applied against existing bodies on Save.

```csharp
public static TCadIpcBooleanOperation Operation(this ComWrapper<ICadIpcExtrudeFeature> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcExtrudeFeature](CADIPC.Feature.ICadIpcExtrudeFeature.md)\>

#### Returns

 [TCadIpcBooleanOperation](CADIPC.Feature.TCadIpcBooleanOperation.md)

### <a id="CADIPC_DotnetHelper_CadApiExtrudeFeatureHelper_SetBodyId_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcExtrudeFeature__System_String_"></a> SetBodyId\(ComWrapper<ICadIpcExtrudeFeature\>, string\)

Set the target body for the boolean operation. Call <code>Save</code> to materialise.

```csharp
public static void SetBodyId(this ComWrapper<ICadIpcExtrudeFeature> extCom, string value)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcExtrudeFeature](CADIPC.Feature.ICadIpcExtrudeFeature.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_DotnetHelper_CadApiExtrudeFeatureHelper_SetDepth_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcExtrudeFeature__System_Double_"></a> SetDepth\(ComWrapper<ICadIpcExtrudeFeature\>, double\)

Set extrusion depth. Call <code>Save</code> on the owning model to materialise.

```csharp
public static void SetDepth(this ComWrapper<ICadIpcExtrudeFeature> extCom, double value)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcExtrudeFeature](CADIPC.Feature.ICadIpcExtrudeFeature.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_DotnetHelper_CadApiExtrudeFeatureHelper_SetOperation_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcExtrudeFeature__CADIPC_Feature_TCadIpcBooleanOperation_"></a> SetOperation\(ComWrapper<ICadIpcExtrudeFeature\>, TCadIpcBooleanOperation\)

Set boolean operation. Call <code>Save</code> on the owning model to materialise.

```csharp
public static void SetOperation(this ComWrapper<ICadIpcExtrudeFeature> extCom, TCadIpcBooleanOperation value)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcExtrudeFeature](CADIPC.Feature.ICadIpcExtrudeFeature.md)\>

`value` [TCadIpcBooleanOperation](CADIPC.Feature.TCadIpcBooleanOperation.md)

### <a id="CADIPC_DotnetHelper_CadApiExtrudeFeatureHelper_SetThickness_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcExtrudeFeature__System_Double_"></a> SetThickness\(ComWrapper<ICadIpcExtrudeFeature\>, double\)

Set shell thickness.

```csharp
public static void SetThickness(this ComWrapper<ICadIpcExtrudeFeature> extCom, double value)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcExtrudeFeature](CADIPC.Feature.ICadIpcExtrudeFeature.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_DotnetHelper_CadApiExtrudeFeatureHelper_SetThicknessDirection_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcExtrudeFeature__System_Boolean_"></a> SetThicknessDirection\(ComWrapper<ICadIpcExtrudeFeature\>, bool\)

Set shell offset direction.

```csharp
public static void SetThicknessDirection(this ComWrapper<ICadIpcExtrudeFeature> extCom, bool value)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcExtrudeFeature](CADIPC.Feature.ICadIpcExtrudeFeature.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CADIPC_DotnetHelper_CadApiExtrudeFeatureHelper_SetUseThickness_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcExtrudeFeature__System_Boolean_"></a> SetUseThickness\(ComWrapper<ICadIpcExtrudeFeature\>, bool\)

Enable/disable shell extrusion.

```csharp
public static void SetUseThickness(this ComWrapper<ICadIpcExtrudeFeature> extCom, bool value)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcExtrudeFeature](CADIPC.Feature.ICadIpcExtrudeFeature.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CADIPC_DotnetHelper_CadApiExtrudeFeatureHelper_Thickness_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcExtrudeFeature__"></a> Thickness\(ComWrapper<ICadIpcExtrudeFeature\>\)

Shell thickness in model length units.

```csharp
public static double Thickness(this ComWrapper<ICadIpcExtrudeFeature> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcExtrudeFeature](CADIPC.Feature.ICadIpcExtrudeFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADIPC_DotnetHelper_CadApiExtrudeFeatureHelper_ThicknessDirection_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcExtrudeFeature__"></a> ThicknessDirection\(ComWrapper<ICadIpcExtrudeFeature\>\)

Shell offset direction from the sketch face.

```csharp
public static bool ThicknessDirection(this ComWrapper<ICadIpcExtrudeFeature> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcExtrudeFeature](CADIPC.Feature.ICadIpcExtrudeFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CADIPC_DotnetHelper_CadApiExtrudeFeatureHelper_UseThickness_CAMAPI_DotnetHelper_ComWrapper_CADIPC_Feature_ICadIpcExtrudeFeature__"></a> UseThickness\(ComWrapper<ICadIpcExtrudeFeature\>\)

True when extrusion is a shell of <code>Thickness</code> rather than a solid.

```csharp
public static bool UseThickness(this ComWrapper<ICadIpcExtrudeFeature> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadIpcExtrudeFeature](CADIPC.Feature.ICadIpcExtrudeFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

