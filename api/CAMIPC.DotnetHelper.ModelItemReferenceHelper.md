# <a id="CAMIPC_DotnetHelper_ModelItemReferenceHelper"></a> Class ModelItemReferenceHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelItemReference](CAMIPC.ModelFormerTypes.ICamIpcModelItemReference.md)

```csharp
public static class ModelItemReferenceHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelItemReferenceHelper](CAMIPC.DotnetHelper.ModelItemReferenceHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelItemReferenceHelper_GetStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItemReference__"></a> GetStock\(ComWrapper<ICamIpcModelItemReference\>\)

```csharp
public static double GetStock(this ComWrapper<ICamIpcModelItemReference> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelItemReference](CAMIPC.ModelFormerTypes.ICamIpcModelItemReference.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ModelItemReferenceHelper_RefType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItemReference__"></a> RefType\(ComWrapper<ICamIpcModelItemReference\>\)

Get the reference type (workpiece or machining result)

```csharp
public static TModelFormerRefToPrevType RefType(this ComWrapper<ICamIpcModelItemReference> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelItemReference](CAMIPC.ModelFormerTypes.ICamIpcModelItemReference.md)\>

#### Returns

 [TModelFormerRefToPrevType](CAMAPI.ModelFormerTypes.TModelFormerRefToPrevType.md)

### <a id="CAMIPC_DotnetHelper_ModelItemReferenceHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItemReference__System_Double_"></a> SetStock\(ComWrapper<ICamIpcModelItemReference\>, double\)

```csharp
public static void SetStock(this ComWrapper<ICamIpcModelItemReference> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelItemReference](CAMIPC.ModelFormerTypes.ICamIpcModelItemReference.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

