# <a id="CAMAPI_DotnetHelper_ModelItemReferenceHelper"></a> Class ModelItemReferenceHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelItemReference](CAMAPI.ModelFormerTypes.ICamApiModelItemReference.md)

```csharp
public static class ModelItemReferenceHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelItemReferenceHelper](CAMAPI.DotnetHelper.ModelItemReferenceHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelItemReferenceHelper_GetStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItemReference__"></a> GetStock\(ComWrapper<ICamApiModelItemReference\>\)

```csharp
public static double GetStock(this ComWrapper<ICamApiModelItemReference> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItemReference](CAMAPI.ModelFormerTypes.ICamApiModelItemReference.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ModelItemReferenceHelper_RefType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItemReference__"></a> RefType\(ComWrapper<ICamApiModelItemReference\>\)

```csharp
public static TModelFormerRefToPrevType RefType(this ComWrapper<ICamApiModelItemReference> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItemReference](CAMAPI.ModelFormerTypes.ICamApiModelItemReference.md)\>

#### Returns

 [TModelFormerRefToPrevType](CAMAPI.ModelFormerTypes.TModelFormerRefToPrevType.md)

### <a id="CAMAPI_DotnetHelper_ModelItemReferenceHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItemReference__System_Double_"></a> SetStock\(ComWrapper<ICamApiModelItemReference\>, double\)

```csharp
public static void SetStock(this ComWrapper<ICamApiModelItemReference> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItemReference](CAMAPI.ModelFormerTypes.ICamApiModelItemReference.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

