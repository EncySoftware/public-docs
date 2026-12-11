# <a id="CAMIPC_DotnetHelper_PmiDatumHelper"></a> Class PmiDatumHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcPmiDatum](CAMIPC.Pmi.ICamIpcPmiDatum.md)

```csharp
public static class PmiDatumHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PmiDatumHelper](CAMIPC.DotnetHelper.PmiDatumHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_PmiDatumHelper_AsPmiDatum_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmi__"></a> AsPmiDatum\(ComWrapper<ICamIpcPmi\>\)

Letter of a datum (pkDatum); null wrapper when the annotation is of another kind or its source gives no letter

```csharp
public static ComWrapper<ICamIpcPmiDatum> AsPmiDatum(this ComWrapper<ICamIpcPmi> pmiCom)
```

#### Parameters

`pmiCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmi](CAMIPC.Pmi.ICamIpcPmi.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiDatum](CAMIPC.Pmi.ICamIpcPmiDatum.md)\>

### <a id="CAMIPC_DotnetHelper_PmiDatumHelper_Letter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Pmi_ICamIpcPmiDatum__"></a> Letter\(ComWrapper<ICamIpcPmiDatum\>\)

As ICamApiPmiDatum.Letter

```csharp
public static string Letter(this ComWrapper<ICamIpcPmiDatum> datumCom)
```

#### Parameters

`datumCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiDatum](CAMIPC.Pmi.ICamIpcPmiDatum.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

