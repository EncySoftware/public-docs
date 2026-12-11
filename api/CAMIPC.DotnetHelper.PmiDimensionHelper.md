# <a id="CAMIPC_DotnetHelper_PmiDimensionHelper"></a> Class PmiDimensionHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcPmiDimension](CAMIPC.Pmi.ICamIpcPmiDimension.md)

```csharp
public static class PmiDimensionHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PmiDimensionHelper](CAMIPC.DotnetHelper.PmiDimensionHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_PmiDimensionHelper_AsPmiDimension_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmi__"></a> AsPmiDimension\(ComWrapper<ICamIpcPmi\>\)

Dimension (pkDimension); null wrapper when the annotation is of another kind

```csharp
public static ComWrapper<ICamIpcPmiDimension> AsPmiDimension(this ComWrapper<ICamIpcPmi> pmiCom)
```

#### Parameters

`pmiCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmi](CAMIPC.Pmi.ICamIpcPmi.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiDimension](CAMIPC.Pmi.ICamIpcPmiDimension.md)\>

### <a id="CAMIPC_DotnetHelper_PmiDimensionHelper_DimensionKind_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiDimension__"></a> DimensionKind\(ComWrapper<ICamIpcPmiDimension\>\)

As ICamApiPmiDimension.DimensionKind

```csharp
public static TCamApiPmiDimensionKind DimensionKind(this ComWrapper<ICamIpcPmiDimension> dimensionCom)
```

#### Parameters

`dimensionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiDimension](CAMIPC.Pmi.ICamIpcPmiDimension.md)\>

#### Returns

 [TCamApiPmiDimensionKind](CAMAPI.Pmi.TCamApiPmiDimensionKind.md)

