# <a id="CAMAPI_DotnetHelper_PmiDimensionHelper"></a> Class PmiDimensionHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiPmiDimension](CAMAPI.Pmi.ICamApiPmiDimension.md)

```csharp
public static class PmiDimensionHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PmiDimensionHelper](CAMAPI.DotnetHelper.PmiDimensionHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_PmiDimensionHelper_AsPmiDimension_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmi__"></a> AsPmiDimension\(ComWrapper<ICamApiPmi\>\)

Dimension (pkDimension); null wrapper when the annotation is of another kind

```csharp
public static ComWrapper<ICamApiPmiDimension> AsPmiDimension(this ComWrapper<ICamApiPmi> pmiCom)
```

#### Parameters

`pmiCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmi](CAMAPI.Pmi.ICamApiPmi.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiDimension](CAMAPI.Pmi.ICamApiPmiDimension.md)\>

### <a id="CAMAPI_DotnetHelper_PmiDimensionHelper_DimensionKind_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiDimension__"></a> DimensionKind\(ComWrapper<ICamApiPmiDimension\>\)

What the dimension measures

```csharp
public static TCamApiPmiDimensionKind DimensionKind(this ComWrapper<ICamApiPmiDimension> dimensionCom)
```

#### Parameters

`dimensionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiDimension](CAMAPI.Pmi.ICamApiPmiDimension.md)\>

#### Returns

 [TCamApiPmiDimensionKind](CAMAPI.Pmi.TCamApiPmiDimensionKind.md)

