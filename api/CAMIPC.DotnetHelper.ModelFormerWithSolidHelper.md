# <a id="CAMIPC_DotnetHelper_ModelFormerWithSolidHelper"></a> Class ModelFormerWithSolidHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelFormerWithSolid](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithSolid.md)

```csharp
public static class ModelFormerWithSolidHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithSolidHelper](CAMIPC.DotnetHelper.ModelFormerWithSolidHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelFormerWithSolidHelper_AddSolidSelected_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithSolid__System_Double_System_Double_System_Double_System_Boolean_"></a> AddSolidSelected\(ComWrapper<ICamIpcModelFormerWithSolid\>, double, double, double, bool\)

Sew the currently selected faces into one solid and add it to the workpiece former.
Defaults match the workpiece-toolbar "Faces" quick-add path: tolerance 0.1, no stock, no bottom clip.

```csharp
public static ComWrapper<ICamIpcListModelItem> AddSolidSelected(this ComWrapper<ICamIpcModelFormerWithSolid> com, double sewTolerance = 0.1, double stock = 0, double bottomLevel = 0, bool useBottomLevel = false)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithSolid](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithSolid.md)\>

`sewTolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`stock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`bottomLevel` [double](https://learn.microsoft.com/dotnet/api/system.double)

`useBottomLevel` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListModelItem](CAMIPC.ModelFormerTypes.ICamIpcListModelItem.md)\>

