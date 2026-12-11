# <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper"></a> Class ScadIpcObjectHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcObjectHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcObjectHelper](SCADIPC.DotnetHelper.ScadIpcObjectHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_AcceptExport_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> AcceptExport\(ComWrapper<IScadIpcObject\>\)

Accept current export state explicitly. Does not synchronize CAM or create Undo.

```csharp
public static void AcceptExport(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_AsAngularDimension_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> AsAngularDimension\(ComWrapper<IScadIpcObject\>\)

Return a typed angular dimension view, or null for another kind.

```csharp
public static ComWrapper<IScadIpcAngularDimension> AsAngularDimension(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_AsArc_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> AsArc\(ComWrapper<IScadIpcObject\>\)

Return a arc view, or null with success for another live object kind.

```csharp
public static ComWrapper<IScadIpcArc> AsArc(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcArc](SCADIPC.Model.IScadIpcArc.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_AsBlockInstance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> AsBlockInstance\(ComWrapper<IScadIpcObject\>\)

Return a typed geometric block-insertion view, or null with
            success for script-controlled insertions and other live kinds.

```csharp
public static ComWrapper<IScadIpcBlockInstance> AsBlockInstance(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockInstance](SCADIPC.Model.IScadIpcBlockInstance.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_AsChamfer_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> AsChamfer\(ComWrapper<IScadIpcObject\>\)

Return a chamfer view, or null with success for another kind.

```csharp
public static ComWrapper<IScadIpcChamfer> AsChamfer(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcChamfer](SCADIPC.Model.IScadIpcChamfer.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_AsCircle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> AsCircle\(ComWrapper<IScadIpcObject\>\)

Return a circle view, or null with success for another live object kind.

```csharp
public static ComWrapper<IScadIpcCircle> AsCircle(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcCircle](SCADIPC.Model.IScadIpcCircle.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_AsDatum_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> AsDatum\(ComWrapper<IScadIpcObject\>\)

Return a typed datum view, or null with success for another live kind.

```csharp
public static ComWrapper<IScadIpcDatum> AsDatum(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_AsFillet_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> AsFillet\(ComWrapper<IScadIpcObject\>\)

Return a fillet view, or null with success for another kind.

```csharp
public static ComWrapper<IScadIpcFillet> AsFillet(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcFillet](SCADIPC.Model.IScadIpcFillet.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_AsFunctionProfile_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> AsFunctionProfile\(ComWrapper<IScadIpcObject\>\)

Return a native function-profile view, or null for another kind.

```csharp
public static ComWrapper<IScadIpcFunctionProfile> AsFunctionProfile(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcFunctionProfile](SCADIPC.Model.IScadIpcFunctionProfile.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_AsHatch_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> AsHatch\(ComWrapper<IScadIpcObject\>\)

Return a typed hatch view, or null with success for another live kind.

```csharp
public static ComWrapper<IScadIpcHatch> AsHatch(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcHatch](SCADIPC.Model.IScadIpcHatch.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_AsLeader_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> AsLeader\(ComWrapper<IScadIpcObject\>\)

Return a typed leader view, or null with success for another live kind.

```csharp
public static ComWrapper<IScadIpcLeader> AsLeader(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_AsLine_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> AsLine\(ComWrapper<IScadIpcObject\>\)

Return a line view, or null with success for another live object kind.

```csharp
public static ComWrapper<IScadIpcLine> AsLine(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLine](SCADIPC.Model.IScadIpcLine.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_AsLinearDimension_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> AsLinearDimension\(ComWrapper<IScadIpcObject\>\)

Return a typed linear dimension view, or null for another kind.

```csharp
public static ComWrapper<IScadIpcLinearDimension> AsLinearDimension(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_AsPoint_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> AsPoint\(ComWrapper<IScadIpcObject\>\)

Return a point view, or null with success for another live object kind.

```csharp
public static ComWrapper<IScadIpcPoint> AsPoint(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPoint](SCADIPC.Model.IScadIpcPoint.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_AsProfile_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> AsProfile\(ComWrapper<IScadIpcObject\>\)

```csharp
public static ComWrapper<IScadIpcProfile> AsProfile(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfile](SCADIPC.Model.IScadIpcProfile.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_AsRadialDimension_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> AsRadialDimension\(ComWrapper<IScadIpcObject\>\)

Return a typed radial dimension view, or null for another kind.

```csharp
public static ComWrapper<IScadIpcRadialDimension> AsRadialDimension(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_AsRectangle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> AsRectangle\(ComWrapper<IScadIpcObject\>\)

```csharp
public static ComWrapper<IScadIpcRectangle> AsRectangle(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRectangle](SCADIPC.Model.IScadIpcRectangle.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_AsRoughness_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> AsRoughness\(ComWrapper<IScadIpcObject\>\)

Return a typed roughness view, or null with success for another live kind.

```csharp
public static ComWrapper<IScadIpcRoughness> AsRoughness(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_AsSpiral_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> AsSpiral\(ComWrapper<IScadIpcObject\>\)

Return a typed native spiral view, or nil for another kind.

```csharp
public static ComWrapper<IScadIpcSpiral> AsSpiral(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpiral](SCADIPC.Model.IScadIpcSpiral.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_AsSpline_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> AsSpline\(ComWrapper<IScadIpcObject\>\)

Return a point-spline view, or null with success for another kind.

```csharp
public static ComWrapper<IScadIpcSpline> AsSpline(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpline](SCADIPC.Model.IScadIpcSpline.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_AsText_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> AsText\(ComWrapper<IScadIpcObject\>\)

Return a typed text view, or null with success for another live kind.

```csharp
public static ComWrapper<IScadIpcText> AsText(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_AsToleranceFrame_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> AsToleranceFrame\(ComWrapper<IScadIpcObject\>\)

Return a typed tolerance-frame view, or null with success for another live kind.

```csharp
public static ComWrapper<IScadIpcToleranceFrame> AsToleranceFrame(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_Explode_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> Explode\(ComWrapper<IScadIpcObject\>\)

Explode an independent rectangle or profile into its native
            elements. The owner is destroyed after success and its wrapper is
            invalid.

```csharp
public static void Explode(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_GetColor_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> GetColor\(ComWrapper<IScadIpcObject\>\)

Windows COLORREF (0x00BBGGRR).

```csharp
public static int GetColor(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_GetExportInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> GetExportInfo\(ComWrapper<IScadIpcObject\>\)

```csharp
public static TScadApiObjectExportInfo GetExportInfo(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [TScadApiObjectExportInfo](SCADAPI.Model.TScadApiObjectExportInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_GetExportable_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> GetExportable\(ComWrapper<IScadIpcObject\>\)

Include this object in native export; does not accept pending export.

```csharp
public static bool GetExportable(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> GetInfo\(ComWrapper<IScadIpcObject\>\)

```csharp
public static TScadApiObjectInfo GetInfo(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [TScadApiObjectInfo](SCADAPI.Model.TScadApiObjectInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_GetLineType_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> GetLineType\(ComWrapper<IScadIpcObject\>\)

Native stored line type; dimension drawing can normalize it to thin solid.

```csharp
public static TScadApiLineType GetLineType(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [TScadApiLineType](SCADAPI.Model.TScadApiLineType.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_GetName_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> GetName\(ComWrapper<IScadIpcObject\>\)

Native name; read it after assignment to obtain the accepted unique name.

```csharp
public static string GetName(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_GetPmi_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> GetPmi\(ComWrapper<IScadIpcObject\>\)

Snapshot of this annotation as PMI (CAMAPI.Pmi): a tolerance frame, a datum or a roughness with the
            interface of its kind, a text or a leader that has text as a note. Null with success for a dimension, which
            gives no PMI yet, for a text or a leader without text and for other kinds. The snapshot does not follow later
            edits: call again to read them.

```csharp
public static ComWrapper<ICamIpcPmi> GetPmi(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmi](CAMIPC.Pmi.ICamIpcPmi.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_GetVisible_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__"></a> GetVisible\(ComWrapper<IScadIpcObject\>\)

Native editor visibility.

```csharp
public static bool GetVisible(this ComWrapper<IScadIpcObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_Mirror_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__System_Double_System_Double_System_Double_System_Double_"></a> Mirror\(ComWrapper<IScadIpcObject\>, double, double, double, double\)

Reflect this independent owner across the infinite line through (X1,Y1) and (X2,Y2) in local XY. Owned parts keep their ownership and IDs. One changed owner is one Undo step; export is not accepted or published.

```csharp
public static void Mirror(this ComWrapper<IScadIpcObject> source, double x1, double y1, double x2, double y2)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_Offset_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__System_Double_"></a> Offset\(ComWrapper<IScadIpcObject\>, double\)

Offset this independent owner in local XY in place. Positive distance is left of an oriented line/profile; circles, arcs and rectangles grow outward. One changed owner is one Undo step; zero is a no-op and preserves Redo. Point and dependent/owned objects are rejected.

```csharp
public static void Offset(this ComWrapper<IScadIpcObject> source, double distance)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`distance` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_SetColor_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__System_Int32_"></a> SetColor\(ComWrapper<IScadIpcObject\>, int\)

Windows COLORREF (0x00BBGGRR).

```csharp
public static void SetColor(this ComWrapper<IScadIpcObject> source, int value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_SetExportable_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__System_Boolean_"></a> SetExportable\(ComWrapper<IScadIpcObject\>, bool\)

Include this object in native export; does not accept pending export.

```csharp
public static void SetExportable(this ComWrapper<IScadIpcObject> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_SetLineType_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__SCADAPI_Model_TScadApiLineType_"></a> SetLineType\(ComWrapper<IScadIpcObject\>, TScadApiLineType\)

Native stored line type; dimension drawing can normalize it to thin solid.

```csharp
public static void SetLineType(this ComWrapper<IScadIpcObject> source, TScadApiLineType value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`value` [TScadApiLineType](SCADAPI.Model.TScadApiLineType.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_SetName_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__System_String_"></a> SetName\(ComWrapper<IScadIpcObject\>, string\)

Native name; read it after assignment to obtain the accepted unique name.

```csharp
public static void SetName(this ComWrapper<IScadIpcObject> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_SetVisible_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__System_Boolean_"></a> SetVisible\(ComWrapper<IScadIpcObject\>, bool\)

Native editor visibility.

```csharp
public static void SetVisible(this ComWrapper<IScadIpcObject> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_Split_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__System_Double_System_Double_"></a> Split\(ComWrapper<IScadIpcObject\>, double, double\)

Split an independent line or arc, or the nearest line/arc part
            of a supported rectangle/profile composite, at the projected point.
            Circles and parametric profiles are not split by the native route. The
            operation may replace the owner and IDs; reacquire objects after the call.

```csharp
public static void Split(this ComWrapper<IScadIpcObject> source, double x, double y)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_Transform_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__System_Double_System_Double_System_Double_System_Double_System_Double_"></a> Transform\(ComWrapper<IScadIpcObject\>, double, double, double, double, double\)

Apply one rigid local-XY transform to this independent owner. Angle is radians; rotate around (PivotX, PivotY), then translate by (DeltaX, DeltaY). Owned parts move with their owner. Requires a supported owner without external constraints or dependents; one changed owner is one Undo step; unchanged geometry preserves Redo. Does not accept export or publish CAM geometry.

```csharp
public static void Transform(this ComWrapper<IScadIpcObject> source, double pivotX, double pivotY, double deltaX, double deltaY, double angle)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`pivotX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`pivotY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`deltaX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`deltaY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_Trim_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__System_Double_System_Double_"></a> Trim\(ComWrapper<IScadIpcObject\>, double, double\)

Follow the native Trim route. X/Y select the point on this
            independent line, arc or circle (or the nearest line/arc part of a
            supported rectangle/profile composite). An independent spline, spiral or
            function profile is removed by the native route as a whole. The operation may replace the
            owner; reacquire it after the call.

```csharp
public static void Trim(this ComWrapper<IScadIpcObject> source, double x, double y)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryAcceptExport_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAcceptExport\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static void TryAcceptExport(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryAsAngularDimension_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsAngularDimension\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcAngularDimension> TryAsAngularDimension(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryAsArc_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsArc\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcArc> TryAsArc(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcArc](SCADIPC.Model.IScadIpcArc.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryAsBlockInstance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsBlockInstance\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcBlockInstance> TryAsBlockInstance(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcBlockInstance](SCADIPC.Model.IScadIpcBlockInstance.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryAsChamfer_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsChamfer\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcChamfer> TryAsChamfer(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcChamfer](SCADIPC.Model.IScadIpcChamfer.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryAsCircle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsCircle\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcCircle> TryAsCircle(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcCircle](SCADIPC.Model.IScadIpcCircle.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryAsDatum_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsDatum\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcDatum> TryAsDatum(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryAsFillet_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsFillet\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcFillet> TryAsFillet(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcFillet](SCADIPC.Model.IScadIpcFillet.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryAsFunctionProfile_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsFunctionProfile\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcFunctionProfile> TryAsFunctionProfile(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcFunctionProfile](SCADIPC.Model.IScadIpcFunctionProfile.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryAsHatch_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsHatch\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcHatch> TryAsHatch(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcHatch](SCADIPC.Model.IScadIpcHatch.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryAsLeader_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsLeader\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcLeader> TryAsLeader(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryAsLine_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsLine\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcLine> TryAsLine(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLine](SCADIPC.Model.IScadIpcLine.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryAsLinearDimension_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsLinearDimension\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcLinearDimension> TryAsLinearDimension(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryAsPoint_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsPoint\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcPoint> TryAsPoint(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcPoint](SCADIPC.Model.IScadIpcPoint.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryAsProfile_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsProfile\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcProfile> TryAsProfile(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcProfile](SCADIPC.Model.IScadIpcProfile.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryAsRadialDimension_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsRadialDimension\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcRadialDimension> TryAsRadialDimension(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryAsRectangle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsRectangle\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcRectangle> TryAsRectangle(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRectangle](SCADIPC.Model.IScadIpcRectangle.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryAsRoughness_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsRoughness\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcRoughness> TryAsRoughness(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRoughness](SCADIPC.Model.IScadIpcRoughness.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryAsSpiral_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsSpiral\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcSpiral> TryAsSpiral(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpiral](SCADIPC.Model.IScadIpcSpiral.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryAsSpline_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsSpline\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcSpline> TryAsSpline(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcSpline](SCADIPC.Model.IScadIpcSpline.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryAsText_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsText\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcText> TryAsText(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryAsToleranceFrame_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsToleranceFrame\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadIpcToleranceFrame> TryAsToleranceFrame(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryExplode_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryExplode\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static void TryExplode(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryGetColor_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetColor\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static int TryGetColor(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryGetExportInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetExportInfo\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static TScadApiObjectExportInfo TryGetExportInfo(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiObjectExportInfo](SCADAPI.Model.TScadApiObjectExportInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryGetExportable_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetExportable\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static bool TryGetExportable(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static TScadApiObjectInfo TryGetInfo(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiObjectInfo](SCADAPI.Model.TScadApiObjectInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryGetLineType_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetLineType\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static TScadApiLineType TryGetLineType(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiLineType](SCADAPI.Model.TScadApiLineType.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryGetName_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetName\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static string TryGetName(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryGetPmi_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetPmi\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static ComWrapper<ICamIpcPmi> TryGetPmi(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmi](CAMIPC.Pmi.ICamIpcPmi.md)\>

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryGetVisible_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetVisible\(ComWrapper<IScadIpcObject\>, out TResultStatus\)

```csharp
public static bool TryGetVisible(this ComWrapper<IScadIpcObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryMirror_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryMirror\(ComWrapper<IScadIpcObject\>, double, double, double, double, out TResultStatus\)

```csharp
public static void TryMirror(this ComWrapper<IScadIpcObject> source, double x1, double y1, double x2, double y2, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryOffset_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryOffset\(ComWrapper<IScadIpcObject\>, double, out TResultStatus\)

```csharp
public static void TryOffset(this ComWrapper<IScadIpcObject> source, double distance, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`distance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TrySetColor_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetColor\(ComWrapper<IScadIpcObject\>, int, out TResultStatus\)

```csharp
public static void TrySetColor(this ComWrapper<IScadIpcObject> source, int value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TrySetExportable_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetExportable\(ComWrapper<IScadIpcObject\>, bool, out TResultStatus\)

```csharp
public static void TrySetExportable(this ComWrapper<IScadIpcObject> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TrySetLineType_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__SCADAPI_Model_TScadApiLineType_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetLineType\(ComWrapper<IScadIpcObject\>, TScadApiLineType, out TResultStatus\)

```csharp
public static void TrySetLineType(this ComWrapper<IScadIpcObject> source, TScadApiLineType value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`value` [TScadApiLineType](SCADAPI.Model.TScadApiLineType.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TrySetName_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetName\(ComWrapper<IScadIpcObject\>, string, out TResultStatus\)

```csharp
public static void TrySetName(this ComWrapper<IScadIpcObject> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TrySetVisible_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetVisible\(ComWrapper<IScadIpcObject\>, bool, out TResultStatus\)

```csharp
public static void TrySetVisible(this ComWrapper<IScadIpcObject> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TrySplit_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySplit\(ComWrapper<IScadIpcObject\>, double, double, out TResultStatus\)

```csharp
public static void TrySplit(this ComWrapper<IScadIpcObject> source, double x, double y, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryTransform_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__System_Double_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryTransform\(ComWrapper<IScadIpcObject\>, double, double, double, double, double, out TResultStatus\)

```csharp
public static void TryTransform(this ComWrapper<IScadIpcObject> source, double pivotX, double pivotY, double deltaX, double deltaY, double angle, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`pivotX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`pivotY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`deltaX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`deltaY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcObjectHelper_TryTrim_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcObject__System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryTrim\(ComWrapper<IScadIpcObject\>, double, double, out TResultStatus\)

```csharp
public static void TryTrim(this ComWrapper<IScadIpcObject> source, double x, double y, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

