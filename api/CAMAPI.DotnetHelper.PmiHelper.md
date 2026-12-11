# <a id="CAMAPI_DotnetHelper_PmiHelper"></a> Class PmiHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiPmi](CAMAPI.Pmi.ICamApiPmi.md)

```csharp
public static class PmiHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PmiHelper](CAMAPI.DotnetHelper.PmiHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_PmiHelper_Kind_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmi__"></a> Kind\(ComWrapper<ICamApiPmi\>\)

Kind of the annotation; the interface it names is on the same object when the source gives it (AsPmiDimension,
AsPmiThread, AsPmiToleranceFrame, AsPmiDatum, AsPmiRoughness), a note gives only Text

```csharp
public static TCamApiPmiKind Kind(this ComWrapper<ICamApiPmi> pmiCom)
```

#### Parameters

`pmiCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmi](CAMAPI.Pmi.ICamApiPmi.md)\>

#### Returns

 [TCamApiPmiKind](CAMAPI.Pmi.TCamApiPmiKind.md)

### <a id="CAMAPI_DotnetHelper_PmiHelper_Text_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmi__"></a> Text\(ComWrapper<ICamApiPmi\>\)

Text of the annotation as it reads, as ICamApiPmi.Text tells: symbols, frames and fractions; empty when the
source gives no text

```csharp
public static string Text(this ComWrapper<ICamApiPmi> pmiCom)
```

#### Parameters

`pmiCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmi](CAMAPI.Pmi.ICamApiPmi.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

