# <a id="CAMAPI_DotnetHelper_WeldSeamModelItemHelper"></a> Class WeldSeamModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiWeldSeamModelItem](CAMAPI.ModelFormerTypes.ICamApiWeldSeamModelItem.md).
Implemented by TWeldSeamModelItem — a weld seam item on TWeldingOp5D / TWeldingOp6D
(added via <code>ICamApiModelFormer.AddSupportedItemsSelected("WeldSeam", ...)</code>).

The same item also exposes [ICamApiCurve5DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve5DModelItem.md) (Stock, Alternate*,
curve geometry, tool vectors, feed points) and [ICamApiProjectCurveModelItem](CAMAPI.ModelFormerTypes.ICamApiProjectCurveModelItem.md)
(ProjectMethod, Is5dCurve) via QueryInterface.
This helper adds welding-specific access: the per-item Multipass override.

```csharp
public static class WeldSeamModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[WeldSeamModelItemHelper](CAMAPI.DotnetHelper.WeldSeamModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_WeldSeamModelItemHelper_AddPass_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiWeldSeamModelItem__System_Double_System_Double_System_Double_"></a> AddPass\(ComWrapper<ICamApiWeldSeamModelItem\>, double, double, double\)

Append a new pass to the list. Throws on failure.

```csharp
public static void AddPass(this ComWrapper<ICamApiWeldSeamModelItem> com, double axialOffset, double sideOffset, double leanOffset)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWeldSeamModelItem](CAMAPI.ModelFormerTypes.ICamApiWeldSeamModelItem.md)\>

`axialOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`sideOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`leanOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_WeldSeamModelItemHelper_AsWeldSeamItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItem__"></a> AsWeldSeamItem\(ComWrapper<ICamApiModelItem\>\)

QueryInterface on a generic [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md). Returns non-null only
for items of type <code>TWeldSeamModelItem</code> (WeldSeam button on welding formers).

```csharp
public static ComWrapper<ICamApiWeldSeamModelItem> AsWeldSeamItem(this ComWrapper<ICamApiModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWeldSeamModelItem](CAMAPI.ModelFormerTypes.ICamApiWeldSeamModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_WeldSeamModelItemHelper_ClearPasses_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiWeldSeamModelItem__"></a> ClearPasses\(ComWrapper<ICamApiWeldSeamModelItem\>\)

Remove all passes. Throws on failure.

```csharp
public static void ClearPasses(this ComWrapper<ICamApiWeldSeamModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWeldSeamModelItem](CAMAPI.ModelFormerTypes.ICamApiWeldSeamModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_WeldSeamModelItemHelper_DeletePass_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiWeldSeamModelItem__System_Int32_"></a> DeletePass\(ComWrapper<ICamApiWeldSeamModelItem\>, int\)

Remove pass #<code class="paramref">index</code>. Throws on failure.

```csharp
public static void DeletePass(this ComWrapper<ICamApiWeldSeamModelItem> com, int index)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWeldSeamModelItem](CAMAPI.ModelFormerTypes.ICamApiWeldSeamModelItem.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_WeldSeamModelItemHelper_GetPass_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiWeldSeamModelItem__System_Int32_"></a> GetPass\(ComWrapper<ICamApiWeldSeamModelItem\>, int\)

Read pass #<code class="paramref">index</code>. Throws if the server reports a failure via TResultStatus
(out-of-range index, missing Multipass XML).
AxialOffset/SideOffset are Linear (project units); LeanOffset is Angular (degrees).

```csharp
public static (double AxialOffset, double SideOffset, double LeanOffset) GetPass(this ComWrapper<ICamApiWeldSeamModelItem> com, int index)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWeldSeamModelItem](CAMAPI.ModelFormerTypes.ICamApiWeldSeamModelItem.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 \([double](https://learn.microsoft.com/dotnet/api/system.double) [AxialOffset](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.double,system.double,system.double\-.axialoffset), [double](https://learn.microsoft.com/dotnet/api/system.double) [SideOffset](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.double,system.double,system.double\-.sideoffset), [double](https://learn.microsoft.com/dotnet/api/system.double) [LeanOffset](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.double,system.double,system.double\-.leanoffset)\)

### <a id="CAMAPI_DotnetHelper_WeldSeamModelItemHelper_MultipassOverrideEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiWeldSeamModelItem__"></a> MultipassOverrideEnabled\(ComWrapper<ICamApiWeldSeamModelItem\>\)

Whether the per-item multipass override is active. When <code>false</code>, the item
inherits the operation-wide Multipass setting.

```csharp
public static bool MultipassOverrideEnabled(this ComWrapper<ICamApiWeldSeamModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWeldSeamModelItem](CAMAPI.ModelFormerTypes.ICamApiWeldSeamModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_WeldSeamModelItemHelper_PassesCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiWeldSeamModelItem__"></a> PassesCount\(ComWrapper<ICamApiWeldSeamModelItem\>\)

Number of passes in the per-item override list (regardless of Enabled flag).

```csharp
public static int PassesCount(this ComWrapper<ICamApiWeldSeamModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWeldSeamModelItem](CAMAPI.ModelFormerTypes.ICamApiWeldSeamModelItem.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_WeldSeamModelItemHelper_SetMultipassOverrideEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiWeldSeamModelItem__System_Boolean_"></a> SetMultipassOverrideEnabled\(ComWrapper<ICamApiWeldSeamModelItem\>, bool\)

```csharp
public static void SetMultipassOverrideEnabled(this ComWrapper<ICamApiWeldSeamModelItem> com, bool value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWeldSeamModelItem](CAMAPI.ModelFormerTypes.ICamApiWeldSeamModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_WeldSeamModelItemHelper_SetPass_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiWeldSeamModelItem__System_Int32_System_Double_System_Double_System_Double_"></a> SetPass\(ComWrapper<ICamApiWeldSeamModelItem\>, int, double, double, double\)

Overwrite pass #<code class="paramref">index</code>. Throws on failure.

```csharp
public static void SetPass(this ComWrapper<ICamApiWeldSeamModelItem> com, int index, double axialOffset, double sideOffset, double leanOffset)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWeldSeamModelItem](CAMAPI.ModelFormerTypes.ICamApiWeldSeamModelItem.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`axialOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`sideOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`leanOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

