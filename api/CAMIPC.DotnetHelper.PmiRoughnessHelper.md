# <a id="CAMIPC_DotnetHelper_PmiRoughnessHelper"></a> Class PmiRoughnessHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcPmiRoughness](CAMIPC.Pmi.ICamIpcPmiRoughness.md)

```csharp
public static class PmiRoughnessHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PmiRoughnessHelper](CAMIPC.DotnetHelper.PmiRoughnessHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_PmiRoughnessHelper_AsPmiRoughness_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmi__"></a> AsPmiRoughness\(ComWrapper<ICamIpcPmi\>\)

Surface roughness (pkRoughness); null wrapper when the annotation is of another kind or its source gives no values

```csharp
public static ComWrapper<ICamIpcPmiRoughness> AsPmiRoughness(this ComWrapper<ICamIpcPmi> pmiCom)
```

#### Parameters

`pmiCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmi](CAMIPC.Pmi.ICamIpcPmi.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiRoughness](CAMIPC.Pmi.ICamIpcPmiRoughness.md)\>

### <a id="CAMIPC_DotnetHelper_PmiRoughnessHelper_IsAllAround_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiRoughness__"></a> IsAllAround\(ComWrapper<ICamIpcPmiRoughness\>\)

As ICamApiPmiRoughness.IsAllAround

```csharp
public static bool IsAllAround(this ComWrapper<ICamIpcPmiRoughness> roughnessCom)
```

#### Parameters

`roughnessCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiRoughness](CAMIPC.Pmi.ICamIpcPmiRoughness.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PmiRoughnessHelper_IsRest_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiRoughness__"></a> IsRest\(ComWrapper<ICamIpcPmiRoughness\>\)

As ICamApiPmiRoughness.IsRest

```csharp
public static bool IsRest(this ComWrapper<ICamIpcPmiRoughness> roughnessCom)
```

#### Parameters

`roughnessCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiRoughness](CAMIPC.Pmi.ICamIpcPmiRoughness.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PmiRoughnessHelper_Lay_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiRoughness__"></a> Lay\(ComWrapper<ICamIpcPmiRoughness\>\)

As ICamApiPmiRoughness.Lay

```csharp
public static TCamApiPmiSurfaceLay Lay(this ComWrapper<ICamIpcPmiRoughness> roughnessCom)
```

#### Parameters

`roughnessCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiRoughness](CAMIPC.Pmi.ICamIpcPmiRoughness.md)\>

#### Returns

 [TCamApiPmiSurfaceLay](CAMAPI.Pmi.TCamApiPmiSurfaceLay.md)

### <a id="CAMIPC_DotnetHelper_PmiRoughnessHelper_MachiningAllowance_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiRoughness__"></a> MachiningAllowance\(ComWrapper<ICamIpcPmiRoughness\>\)

As ICamApiPmiRoughness.MachiningAllowance

```csharp
public static string MachiningAllowance(this ComWrapper<ICamIpcPmiRoughness> roughnessCom)
```

#### Parameters

`roughnessCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiRoughness](CAMIPC.Pmi.ICamIpcPmiRoughness.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PmiRoughnessHelper_MaterialRemoval_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiRoughness__"></a> MaterialRemoval\(ComWrapper<ICamIpcPmiRoughness\>\)

As ICamApiPmiRoughness.MaterialRemoval

```csharp
public static TCamApiPmiMaterialRemoval MaterialRemoval(this ComWrapper<ICamIpcPmiRoughness> roughnessCom)
```

#### Parameters

`roughnessCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiRoughness](CAMIPC.Pmi.ICamIpcPmiRoughness.md)\>

#### Returns

 [TCamApiPmiMaterialRemoval](CAMAPI.Pmi.TCamApiPmiMaterialRemoval.md)

### <a id="CAMIPC_DotnetHelper_PmiRoughnessHelper_Parameter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiRoughness__"></a> Parameter\(ComWrapper<ICamIpcPmiRoughness\>\)

As ICamApiPmiRoughness.Parameter

```csharp
public static string Parameter(this ComWrapper<ICamIpcPmiRoughness> roughnessCom)
```

#### Parameters

`roughnessCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiRoughness](CAMIPC.Pmi.ICamIpcPmiRoughness.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PmiRoughnessHelper_ParameterValue_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiRoughness__"></a> ParameterValue\(ComWrapper<ICamIpcPmiRoughness\>\)

As ICamApiPmiRoughness.ParameterValue

```csharp
public static double ParameterValue(this ComWrapper<ICamIpcPmiRoughness> roughnessCom)
```

#### Parameters

`roughnessCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiRoughness](CAMIPC.Pmi.ICamIpcPmiRoughness.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PmiRoughnessHelper_PrimaryRequirement_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiRoughness__"></a> PrimaryRequirement\(ComWrapper<ICamIpcPmiRoughness\>\)

As ICamApiPmiRoughness.PrimaryRequirement

```csharp
public static string PrimaryRequirement(this ComWrapper<ICamIpcPmiRoughness> roughnessCom)
```

#### Parameters

`roughnessCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiRoughness](CAMIPC.Pmi.ICamIpcPmiRoughness.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PmiRoughnessHelper_ProductionMethod_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiRoughness__"></a> ProductionMethod\(ComWrapper<ICamIpcPmiRoughness\>\)

As ICamApiPmiRoughness.ProductionMethod

```csharp
public static string ProductionMethod(this ComWrapper<ICamIpcPmiRoughness> roughnessCom)
```

#### Parameters

`roughnessCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiRoughness](CAMIPC.Pmi.ICamIpcPmiRoughness.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PmiRoughnessHelper_SecondaryRequirement_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiRoughness__"></a> SecondaryRequirement\(ComWrapper<ICamIpcPmiRoughness\>\)

As ICamApiPmiRoughness.SecondaryRequirement

```csharp
public static string SecondaryRequirement(this ComWrapper<ICamIpcPmiRoughness> roughnessCom)
```

#### Parameters

`roughnessCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiRoughness](CAMIPC.Pmi.ICamIpcPmiRoughness.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

