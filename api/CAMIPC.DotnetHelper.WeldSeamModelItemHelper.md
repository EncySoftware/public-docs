# <a id="CAMIPC_DotnetHelper_WeldSeamModelItemHelper"></a> Class WeldSeamModelItemHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcWeldSeamModelItem](CAMIPC.ModelFormerTypes.ICamIpcWeldSeamModelItem.md) — weld seam item
on TWeldingOp5D / TWeldingOp6D over IPC.

```csharp
public static class WeldSeamModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[WeldSeamModelItemHelper](CAMIPC.DotnetHelper.WeldSeamModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_WeldSeamModelItemHelper_AddPass_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcWeldSeamModelItem__System_Double_System_Double_System_Double_"></a> AddPass\(ComWrapper<ICamIpcWeldSeamModelItem\>, double, double, double\)

Append a new pass. Throws on failure.

```csharp
public static void AddPass(this ComWrapper<ICamIpcWeldSeamModelItem> com, double axialOffset, double sideOffset, double leanOffset)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcWeldSeamModelItem](CAMIPC.ModelFormerTypes.ICamIpcWeldSeamModelItem.md)\>

`axialOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`sideOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`leanOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_WeldSeamModelItemHelper_ClearPasses_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcWeldSeamModelItem__"></a> ClearPasses\(ComWrapper<ICamIpcWeldSeamModelItem\>\)

Remove all passes. Throws on failure.

```csharp
public static void ClearPasses(this ComWrapper<ICamIpcWeldSeamModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcWeldSeamModelItem](CAMIPC.ModelFormerTypes.ICamIpcWeldSeamModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_WeldSeamModelItemHelper_DeletePass_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcWeldSeamModelItem__System_Int32_"></a> DeletePass\(ComWrapper<ICamIpcWeldSeamModelItem\>, int\)

Remove pass #<code class="paramref">index</code>. Throws on failure.

```csharp
public static void DeletePass(this ComWrapper<ICamIpcWeldSeamModelItem> com, int index)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcWeldSeamModelItem](CAMIPC.ModelFormerTypes.ICamIpcWeldSeamModelItem.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_WeldSeamModelItemHelper_GetPass_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcWeldSeamModelItem__System_Int32_"></a> GetPass\(ComWrapper<ICamIpcWeldSeamModelItem\>, int\)

Read pass #<code class="paramref">index</code>.
Throws if the server reports a failure via TExecuteContext.ResultStatus.
AxialOffset/SideOffset are Linear (project units); LeanOffset is Angular (degrees).

```csharp
public static (double AxialOffset, double SideOffset, double LeanOffset) GetPass(this ComWrapper<ICamIpcWeldSeamModelItem> com, int index)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcWeldSeamModelItem](CAMIPC.ModelFormerTypes.ICamIpcWeldSeamModelItem.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 \([double](https://learn.microsoft.com/dotnet/api/system.double) [AxialOffset](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.double,system.double,system.double\-.axialoffset), [double](https://learn.microsoft.com/dotnet/api/system.double) [SideOffset](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.double,system.double,system.double\-.sideoffset), [double](https://learn.microsoft.com/dotnet/api/system.double) [LeanOffset](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.double,system.double,system.double\-.leanoffset)\)

### <a id="CAMIPC_DotnetHelper_WeldSeamModelItemHelper_MultipassOverrideEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcWeldSeamModelItem__"></a> MultipassOverrideEnabled\(ComWrapper<ICamIpcWeldSeamModelItem\>\)

Whether the per-item multipass override is active.

```csharp
public static bool MultipassOverrideEnabled(this ComWrapper<ICamIpcWeldSeamModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcWeldSeamModelItem](CAMIPC.ModelFormerTypes.ICamIpcWeldSeamModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_WeldSeamModelItemHelper_PassesCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcWeldSeamModelItem__"></a> PassesCount\(ComWrapper<ICamIpcWeldSeamModelItem\>\)

Number of passes in the per-item override list.

```csharp
public static int PassesCount(this ComWrapper<ICamIpcWeldSeamModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcWeldSeamModelItem](CAMIPC.ModelFormerTypes.ICamIpcWeldSeamModelItem.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_WeldSeamModelItemHelper_SetMultipassOverrideEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcWeldSeamModelItem__System_Boolean_"></a> SetMultipassOverrideEnabled\(ComWrapper<ICamIpcWeldSeamModelItem\>, bool\)

```csharp
public static void SetMultipassOverrideEnabled(this ComWrapper<ICamIpcWeldSeamModelItem> com, bool value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcWeldSeamModelItem](CAMIPC.ModelFormerTypes.ICamIpcWeldSeamModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_WeldSeamModelItemHelper_SetPass_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcWeldSeamModelItem__System_Int32_System_Double_System_Double_System_Double_"></a> SetPass\(ComWrapper<ICamIpcWeldSeamModelItem\>, int, double, double, double\)

Overwrite pass #<code class="paramref">index</code>. Throws on failure.

```csharp
public static void SetPass(this ComWrapper<ICamIpcWeldSeamModelItem> com, int index, double axialOffset, double sideOffset, double leanOffset)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcWeldSeamModelItem](CAMIPC.ModelFormerTypes.ICamIpcWeldSeamModelItem.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`axialOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`sideOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`leanOffset` [double](https://learn.microsoft.com/dotnet/api/system.double)

