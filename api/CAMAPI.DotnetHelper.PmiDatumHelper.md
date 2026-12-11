# <a id="CAMAPI_DotnetHelper_PmiDatumHelper"></a> Class PmiDatumHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiPmiDatum](CAMAPI.Pmi.ICamApiPmiDatum.md)

```csharp
public static class PmiDatumHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PmiDatumHelper](CAMAPI.DotnetHelper.PmiDatumHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_PmiDatumHelper_AsPmiDatum_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmi__"></a> AsPmiDatum\(ComWrapper<ICamApiPmi\>\)

Letter of a datum (pkDatum); null wrapper when the annotation is of another kind or its source gives no letter

```csharp
public static ComWrapper<ICamApiPmiDatum> AsPmiDatum(this ComWrapper<ICamApiPmi> pmiCom)
```

#### Parameters

`pmiCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmi](CAMAPI.Pmi.ICamApiPmi.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiDatum](CAMAPI.Pmi.ICamApiPmiDatum.md)\>

### <a id="CAMAPI_DotnetHelper_PmiDatumHelper_Letter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiDatum__"></a> Letter\(ComWrapper<ICamApiPmiDatum\>\)

Datum letter

```csharp
public static string Letter(this ComWrapper<ICamApiPmiDatum> datumCom)
```

#### Parameters

`datumCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiDatum](CAMAPI.Pmi.ICamApiPmiDatum.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

