# <a id="CAMAPI_DotnetHelper_PmiRoughnessHelper"></a> Class PmiRoughnessHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiPmiRoughness](CAMAPI.Pmi.ICamApiPmiRoughness.md)

```csharp
public static class PmiRoughnessHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PmiRoughnessHelper](CAMAPI.DotnetHelper.PmiRoughnessHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_PmiRoughnessHelper_AsPmiRoughness_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmi__"></a> AsPmiRoughness\(ComWrapper<ICamApiPmi\>\)

Surface roughness (pkRoughness); null wrapper when the annotation is of another kind or its source gives no values

```csharp
public static ComWrapper<ICamApiPmiRoughness> AsPmiRoughness(this ComWrapper<ICamApiPmi> pmiCom)
```

#### Parameters

`pmiCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmi](CAMAPI.Pmi.ICamApiPmi.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiRoughness](CAMAPI.Pmi.ICamApiPmiRoughness.md)\>

### <a id="CAMAPI_DotnetHelper_PmiRoughnessHelper_IsAllAround_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiRoughness__"></a> IsAllAround\(ComWrapper<ICamApiPmiRoughness\>\)

Whether the requirement applies all around the outline

```csharp
public static bool IsAllAround(this ComWrapper<ICamApiPmiRoughness> roughnessCom)
```

#### Parameters

`roughnessCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiRoughness](CAMAPI.Pmi.ICamApiPmiRoughness.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PmiRoughnessHelper_IsRest_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiRoughness__"></a> IsRest\(ComWrapper<ICamApiPmiRoughness\>\)

Whether the symbol has the "(√)" mark after it: the requirement applies to all the other surfaces of the part

```csharp
public static bool IsRest(this ComWrapper<ICamApiPmiRoughness> roughnessCom)
```

#### Parameters

`roughnessCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiRoughness](CAMAPI.Pmi.ICamApiPmiRoughness.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PmiRoughnessHelper_Lay_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiRoughness__"></a> Lay\(ComWrapper<ICamApiPmiRoughness\>\)

Direction of the surface lay

```csharp
public static TCamApiPmiSurfaceLay Lay(this ComWrapper<ICamApiPmiRoughness> roughnessCom)
```

#### Parameters

`roughnessCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiRoughness](CAMAPI.Pmi.ICamApiPmiRoughness.md)\>

#### Returns

 [TCamApiPmiSurfaceLay](CAMAPI.Pmi.TCamApiPmiSurfaceLay.md)

### <a id="CAMAPI_DotnetHelper_PmiRoughnessHelper_MachiningAllowance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiRoughness__"></a> MachiningAllowance\(ComWrapper<ICamApiPmiRoughness\>\)

Machining allowance as written, empty when none

```csharp
public static string MachiningAllowance(this ComWrapper<ICamApiPmiRoughness> roughnessCom)
```

#### Parameters

`roughnessCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiRoughness](CAMAPI.Pmi.ICamApiPmiRoughness.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PmiRoughnessHelper_MaterialRemoval_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiRoughness__"></a> MaterialRemoval\(ComWrapper<ICamApiPmiRoughness\>\)

Whether the symbol asks to remove material

```csharp
public static TCamApiPmiMaterialRemoval MaterialRemoval(this ComWrapper<ICamApiPmiRoughness> roughnessCom)
```

#### Parameters

`roughnessCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiRoughness](CAMAPI.Pmi.ICamApiPmiRoughness.md)\>

#### Returns

 [TCamApiPmiMaterialRemoval](CAMAPI.Pmi.TCamApiPmiMaterialRemoval.md)

### <a id="CAMAPI_DotnetHelper_PmiRoughnessHelper_Parameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiRoughness__"></a> Parameter\(ComWrapper<ICamApiPmiRoughness\>\)

Parameter of the first requirement: Ra, Rz, Rmax, Rq, Rp, Rt, Sm, tp or S; empty when the requirement does not start with one followed by a number

```csharp
public static string Parameter(this ComWrapper<ICamApiPmiRoughness> roughnessCom)
```

#### Parameters

`roughnessCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiRoughness](CAMAPI.Pmi.ICamApiPmiRoughness.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PmiRoughnessHelper_ParameterValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiRoughness__"></a> ParameterValue\(ComWrapper<ICamApiPmiRoughness\>\)

Number of the first requirement after its Parameter, as written (micrometres by ISO 1302); 0 when Parameter is empty

```csharp
public static double ParameterValue(this ComWrapper<ICamApiPmiRoughness> roughnessCom)
```

#### Parameters

`roughnessCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiRoughness](CAMAPI.Pmi.ICamApiPmiRoughness.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PmiRoughnessHelper_PrimaryRequirement_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiRoughness__"></a> PrimaryRequirement\(ComWrapper<ICamApiPmiRoughness\>\)

First requirement as written, empty when none

```csharp
public static string PrimaryRequirement(this ComWrapper<ICamApiPmiRoughness> roughnessCom)
```

#### Parameters

`roughnessCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiRoughness](CAMAPI.Pmi.ICamApiPmiRoughness.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PmiRoughnessHelper_ProductionMethod_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiRoughness__"></a> ProductionMethod\(ComWrapper<ICamApiPmiRoughness\>\)

Production method, empty when none

```csharp
public static string ProductionMethod(this ComWrapper<ICamApiPmiRoughness> roughnessCom)
```

#### Parameters

`roughnessCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiRoughness](CAMAPI.Pmi.ICamApiPmiRoughness.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PmiRoughnessHelper_SecondaryRequirement_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiRoughness__"></a> SecondaryRequirement\(ComWrapper<ICamApiPmiRoughness\>\)

Second requirement as written, empty when none

```csharp
public static string SecondaryRequirement(this ComWrapper<ICamApiPmiRoughness> roughnessCom)
```

#### Parameters

`roughnessCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiRoughness](CAMAPI.Pmi.ICamApiPmiRoughness.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

