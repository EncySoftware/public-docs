# <a id="CAMAPI_DotnetHelper_ModelFormerWithPrismHelper"></a> Class ModelFormerWithPrismHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerWithPrism](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPrism.md)

```csharp
public static class ModelFormerWithPrismHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithPrismHelper](CAMAPI.DotnetHelper.ModelFormerWithPrismHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPrismHelper_AddPrismSelected_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPrism__System_Double_System_Double_System_Double_System_Boolean_System_Int32_"></a> AddPrismSelected\(ComWrapper<ICamApiModelFormerWithPrism\>, double, double, double, bool, int\)

```csharp
public static ComWrapper<ICamApiListModelItem> AddPrismSelected(this ComWrapper<ICamApiModelFormerWithPrism> com, double topLevel, double bottomLevel, double stock, bool useCustomBottomLevel, int axisIndex)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPrism](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPrism.md)\>

`topLevel` [double](https://learn.microsoft.com/dotnet/api/system.double)

`bottomLevel` [double](https://learn.microsoft.com/dotnet/api/system.double)

`stock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`useCustomBottomLevel` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`axisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPrismHelper_AsWithPrism_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> AsWithPrism\(ComWrapper<ICamApiModelFormer\>\)

```csharp
public static ComWrapper<ICamApiModelFormerWithPrism> AsWithPrism(this ComWrapper<ICamApiModelFormer> mfCom)
```

#### Parameters

`mfCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPrism](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPrism.md)\>

