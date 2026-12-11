# <a id="CAMAPI_DotnetHelper_ModelFormerWithSolidHelper"></a> Class ModelFormerWithSolidHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerWithSolid](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithSolid.md).
Throwing wrappers hide the raw [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md) out-parameter; consumers
(scenarios, generated playback code) catch validation failures via try/catch on Exception.

```csharp
public static class ModelFormerWithSolidHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithSolidHelper](CAMAPI.DotnetHelper.ModelFormerWithSolidHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerWithSolidHelper_AddSolidSelected_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithSolid_System_Double_System_Double_System_Double_System_Boolean_"></a> AddSolidSelected\(ICamApiModelFormerWithSolid, double, double, double, bool\)

Sew selected faces/meshes into a single solid and add it to the former.
Defaults match the workpiece-setup toolbar "Faces" quick-add path: tolerance 0.1, no stock, no bottom clip.
Throws on validation failure (NaN/Infinity, non-positive SewTolerance, BottomLevel out of geometry Z range while UseBottomLevel=true).

```csharp
public static ICamApiListModelItem AddSolidSelected(this ICamApiModelFormerWithSolid former, double sewTolerance, double stock, double bottomLevel, bool useBottomLevel)
```

#### Parameters

`former` [ICamApiModelFormerWithSolid](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithSolid.md)

`sewTolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`stock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`bottomLevel` [double](https://learn.microsoft.com/dotnet/api/system.double)

`useBottomLevel` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithSolidHelper_AddSolidSelected_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithSolid__System_Double_System_Double_System_Double_System_Boolean_"></a> AddSolidSelected\(ComWrapper<ICamApiModelFormerWithSolid\>, double, double, double, bool\)

Sew selected faces/meshes into a single solid and add it to the former.
Defaults match the workpiece-setup toolbar "Faces" quick-add path: tolerance 0.1, no stock, no bottom clip.
Throws on validation failure (NaN/Infinity, non-positive SewTolerance, BottomLevel out of geometry Z range while UseBottomLevel=true).

```csharp
public static ComWrapper<ICamApiListModelItem> AddSolidSelected(this ComWrapper<ICamApiModelFormerWithSolid> com, double sewTolerance = 0.1, double stock = 0, double bottomLevel = 0, bool useBottomLevel = false)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithSolid](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithSolid.md)\>

`sewTolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`stock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`bottomLevel` [double](https://learn.microsoft.com/dotnet/api/system.double)

`useBottomLevel` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithSolidHelper_AsWithSolid_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> AsWithSolid\(ComWrapper<ICamApiModelFormer\>\)

```csharp
public static ComWrapper<ICamApiModelFormerWithSolid> AsWithSolid(this ComWrapper<ICamApiModelFormer> mfCom)
```

#### Parameters

`mfCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithSolid](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithSolid.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithSolidHelper_TryAddSolidSelected_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithSolid__System_Double_System_Double_System_Double_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddSolidSelected\(ComWrapper<ICamApiModelFormerWithSolid\>, double, double, double, bool, out TResultStatus\)

Variant that returns the raw [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md) for callers that need to inspect the error code.

```csharp
public static ComWrapper<ICamApiListModelItem> TryAddSolidSelected(this ComWrapper<ICamApiModelFormerWithSolid> com, double sewTolerance, double stock, double bottomLevel, bool useBottomLevel, out TResultStatus status)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithSolid](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithSolid.md)\>

`sewTolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`stock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`bottomLevel` [double](https://learn.microsoft.com/dotnet/api/system.double)

`useBottomLevel` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)\>

