# <a id="SCADAPI_DotnetHelper_ScadObjectHelper"></a> Class ScadObjectHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Live plane objects. Dispose returned wrappers and reacquire after drawing reload.

```csharp
public static class ScadObjectHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadObjectHelper](SCADAPI.DotnetHelper.ScadObjectHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AcceptExport_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AcceptExport\(ComWrapper<IScadApiObject\>\)

```csharp
public static void AcceptExport(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsAngularDimension_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsAngularDimension\(ComWrapper<IScadApiObject\>\)

AsAngularDimension using the native typed interface.

```csharp
public static ComWrapper<IScadApiAngularDimension> AsAngularDimension(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiAngularDimension](SCADAPI.Model.IScadApiAngularDimension.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsArc_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsArc\(ComWrapper<IScadApiObject\>\)

Return a arc view, or an IsNull wrapper with success for another live kind.

```csharp
public static ComWrapper<IScadApiArc> AsArc(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiArc](SCADAPI.Model.IScadApiArc.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsBlockInstance_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsBlockInstance\(ComWrapper<IScadApiObject\>\)

Return a geometric block-insertion view, or an empty wrapper
            for script-controlled insertions and other live kinds.

```csharp
public static ComWrapper<IScadApiBlockInstance> AsBlockInstance(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockInstance](SCADAPI.Model.IScadApiBlockInstance.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsChamfer_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsChamfer\(ComWrapper<IScadApiObject\>\)

Return a chamfer view, or an IsNull wrapper for another kind.

```csharp
public static ComWrapper<IScadApiChamfer> AsChamfer(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiChamfer](SCADAPI.Model.IScadApiChamfer.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsCircle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsCircle\(ComWrapper<IScadApiObject\>\)

Return a circle view, or an IsNull wrapper with success for another live kind.

```csharp
public static ComWrapper<IScadApiCircle> AsCircle(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiCircle](SCADAPI.Model.IScadApiCircle.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsDatum_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsDatum\(ComWrapper<IScadApiObject\>\)

AsDatum through the native typed interface.

```csharp
public static ComWrapper<IScadApiDatum> AsDatum(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsFillet_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsFillet\(ComWrapper<IScadApiObject\>\)

Return a fillet view, or an IsNull wrapper for another kind.

```csharp
public static ComWrapper<IScadApiFillet> AsFillet(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiFillet](SCADAPI.Model.IScadApiFillet.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsFunctionProfile_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsFunctionProfile\(ComWrapper<IScadApiObject\>\)

Return a native function-profile view or an empty wrapper for another kind.

```csharp
public static ComWrapper<IScadApiFunctionProfile> AsFunctionProfile(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiFunctionProfile](SCADAPI.Model.IScadApiFunctionProfile.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsHatch_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsHatch\(ComWrapper<IScadApiObject\>\)

AsHatch through the native typed interface.

```csharp
public static ComWrapper<IScadApiHatch> AsHatch(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiHatch](SCADAPI.Model.IScadApiHatch.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsLeader_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsLeader\(ComWrapper<IScadApiObject\>\)

AsLeader through the native typed interface.

```csharp
public static ComWrapper<IScadApiLeader> AsLeader(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeader](SCADAPI.Model.IScadApiLeader.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsLine_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsLine\(ComWrapper<IScadApiObject\>\)

Returns an IsNull wrapper with success for another live object kind.

```csharp
public static ComWrapper<IScadApiLine> AsLine(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLine](SCADAPI.Model.IScadApiLine.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsLinearDimension_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsLinearDimension\(ComWrapper<IScadApiObject\>\)

AsLinearDimension using the native typed interface.

```csharp
public static ComWrapper<IScadApiLinearDimension> AsLinearDimension(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLinearDimension](SCADAPI.Model.IScadApiLinearDimension.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsPoint\(ComWrapper<IScadApiObject\>\)

Return a point view, or an IsNull wrapper with success for another live kind.

```csharp
public static ComWrapper<IScadApiPoint> AsPoint(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPoint](SCADAPI.Model.IScadApiPoint.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsProfile_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsProfile\(ComWrapper<IScadApiObject\>\)

```csharp
public static ComWrapper<IScadApiProfile> AsProfile(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfile](SCADAPI.Model.IScadApiProfile.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsRadialDimension_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsRadialDimension\(ComWrapper<IScadApiObject\>\)

AsRadialDimension using the native typed interface.

```csharp
public static ComWrapper<IScadApiRadialDimension> AsRadialDimension(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRadialDimension](SCADAPI.Model.IScadApiRadialDimension.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsRectangle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsRectangle\(ComWrapper<IScadApiObject\>\)

```csharp
public static ComWrapper<IScadApiRectangle> AsRectangle(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRectangle](SCADAPI.Model.IScadApiRectangle.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsRoughness_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsRoughness\(ComWrapper<IScadApiObject\>\)

AsRoughness through the native typed interface.

```csharp
public static ComWrapper<IScadApiRoughness> AsRoughness(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughness](SCADAPI.Model.IScadApiRoughness.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsSection_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsSection\(ComWrapper<IScadApiObject\>\)

AsSection through the native SCAD API.

```csharp
public static ComWrapper<IScadApiSection> AsSection(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsSectionLabel_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsSectionLabel\(ComWrapper<IScadApiObject\>\)

AsSectionLabel through the native SCAD API.

```csharp
public static ComWrapper<IScadApiSectionLabel> AsSectionLabel(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsSpiral_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsSpiral\(ComWrapper<IScadApiObject\>\)

```csharp
public static ComWrapper<IScadApiSpiral> AsSpiral(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpiral](SCADAPI.Model.IScadApiSpiral.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsSpline_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsSpline\(ComWrapper<IScadApiObject\>\)

```csharp
public static ComWrapper<IScadApiSpline> AsSpline(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpline](SCADAPI.Model.IScadApiSpline.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsTable_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsTable\(ComWrapper<IScadApiObject\>\)

AsTable through the native SCAD API.

```csharp
public static ComWrapper<IScadApiTable> AsTable(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsText_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsText\(ComWrapper<IScadApiObject\>\)

AsText through the native typed interface.

```csharp
public static ComWrapper<IScadApiText> AsText(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiText](SCADAPI.Model.IScadApiText.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_AsToleranceFrame_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> AsToleranceFrame\(ComWrapper<IScadApiObject\>\)

AsToleranceFrame through the native typed interface.

```csharp
public static ComWrapper<IScadApiToleranceFrame> AsToleranceFrame(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrame](SCADAPI.Model.IScadApiToleranceFrame.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_Explode_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> Explode\(ComWrapper<IScadApiObject\>\)

Explode an independent rectangle or profile. Reacquire the
            owner and its parts after a successful call.

```csharp
public static void Explode(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_GetColor_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> GetColor\(ComWrapper<IScadApiObject\>\)

Read Color through its COM property.

```csharp
public static int GetColor(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_GetColorSource_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> GetColorSource\(ComWrapper<IScadApiObject\>\)

Read the object's color source.

```csharp
public static TScadApiStyleSource GetColorSource(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [TScadApiStyleSource](SCADAPI.Model.TScadApiStyleSource.md)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_GetExportInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> GetExportInfo\(ComWrapper<IScadApiObject\>\)

```csharp
public static TScadApiObjectExportInfo GetExportInfo(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [TScadApiObjectExportInfo](SCADAPI.Model.TScadApiObjectExportInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_GetExportable_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> GetExportable\(ComWrapper<IScadApiObject\>\)

Read Exportable through its COM property.

```csharp
public static bool GetExportable(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> GetInfo\(ComWrapper<IScadApiObject\>\)

```csharp
public static TScadApiObjectInfo GetInfo(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [TScadApiObjectInfo](SCADAPI.Model.TScadApiObjectInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_GetLayerId_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> GetLayerId\(ComWrapper<IScadApiObject\>\)

Read the drawing-local runtime layer ID.

```csharp
public static long GetLayerId(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_GetLineType_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> GetLineType\(ComWrapper<IScadApiObject\>\)

Read LineType through its COM property.

```csharp
public static TScadApiLineType GetLineType(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [TScadApiLineType](SCADAPI.Model.TScadApiLineType.md)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_GetLineTypeSource_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> GetLineTypeSource\(ComWrapper<IScadApiObject\>\)

Read the object's line type source.

```csharp
public static TScadApiStyleSource GetLineTypeSource(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [TScadApiStyleSource](SCADAPI.Model.TScadApiStyleSource.md)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_GetName_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> GetName\(ComWrapper<IScadApiObject\>\)

Read Name through its COM property.

```csharp
public static string GetName(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_GetPmi_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> GetPmi\(ComWrapper<IScadApiObject\>\)

Snapshot of this annotation as PMI (CAMAPI.Pmi): a tolerance frame, a datum or a roughness with the
            interface of its kind, a text or a leader that has text as a note. An IsNull wrapper for a dimension, which
            gives no PMI yet, for a text or a leader without text and for other kinds. The snapshot does not follow later
            edits: call again to read them.

```csharp
public static ComWrapper<ICamApiPmi> GetPmi(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamApiPmi](CAMAPI.Pmi.ICamApiPmi.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_GetVisible_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__"></a> GetVisible\(ComWrapper<IScadApiObject\>\)

Read Visible through its COM property.

```csharp
public static bool GetVisible(this ComWrapper<IScadApiObject> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_Mirror_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__System_Double_System_Double_System_Double_System_Double_"></a> Mirror\(ComWrapper<IScadApiObject\>, double, double, double, double\)

Reflect the independent owner across an infinite local-XY line. One changed owner is one Undo step; call UpdateGeometry to publish.

```csharp
public static void Mirror(this ComWrapper<IScadApiObject> source, double x1, double y1, double x2, double y2)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_Offset_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__System_Double_"></a> Offset\(ComWrapper<IScadApiObject\>, double\)

Offset the independent owner in local XY. Positive distance is left of an oriented line/profile; circles, arcs and rectangles grow outward. One changed owner is one Undo step; call UpdateGeometry to publish.

```csharp
public static void Offset(this ComWrapper<IScadApiObject> source, double distance)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`distance` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_SetColor_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__System_Int32_"></a> SetColor\(ComWrapper<IScadApiObject\>, int\)

Set Color through its COM property; failures raise a COM exception.

```csharp
public static void SetColor(this ComWrapper<IScadApiObject> source, int value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_SetColorSource_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__SCADAPI_Model_TScadApiStyleSource_"></a> SetColorSource\(ComWrapper<IScadApiObject\>, TScadApiStyleSource\)

Change only the color source, preserving the object's own color.

```csharp
public static void SetColorSource(this ComWrapper<IScadApiObject> source, TScadApiStyleSource value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`value` [TScadApiStyleSource](SCADAPI.Model.TScadApiStyleSource.md)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_SetExportable_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__System_Boolean_"></a> SetExportable\(ComWrapper<IScadApiObject\>, bool\)

Set Exportable through its COM property; failures raise a COM exception.

```csharp
public static void SetExportable(this ComWrapper<IScadApiObject> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_SetLayerId_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__System_Int64_"></a> SetLayerId\(ComWrapper<IScadApiObject\>, long\)

Set the drawing-local runtime layer ID.

```csharp
public static void SetLayerId(this ComWrapper<IScadApiObject> source, long value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`value` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_SetLineType_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__SCADAPI_Model_TScadApiLineType_"></a> SetLineType\(ComWrapper<IScadApiObject\>, TScadApiLineType\)

Set LineType through its COM property; failures raise a COM exception.

```csharp
public static void SetLineType(this ComWrapper<IScadApiObject> source, TScadApiLineType value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`value` [TScadApiLineType](SCADAPI.Model.TScadApiLineType.md)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_SetLineTypeSource_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__SCADAPI_Model_TScadApiStyleSource_"></a> SetLineTypeSource\(ComWrapper<IScadApiObject\>, TScadApiStyleSource\)

Change only the line type source, preserving the object's own line type.

```csharp
public static void SetLineTypeSource(this ComWrapper<IScadApiObject> source, TScadApiStyleSource value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`value` [TScadApiStyleSource](SCADAPI.Model.TScadApiStyleSource.md)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_SetName_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__System_String_"></a> SetName\(ComWrapper<IScadApiObject\>, string\)

Set Name through its COM property; failures raise a COM exception.

```csharp
public static void SetName(this ComWrapper<IScadApiObject> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_SetVisible_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__System_Boolean_"></a> SetVisible\(ComWrapper<IScadApiObject\>, bool\)

Set Visible through its COM property; failures raise a COM exception.

```csharp
public static void SetVisible(this ComWrapper<IScadApiObject> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_Split_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__System_Double_System_Double_"></a> Split\(ComWrapper<IScadApiObject\>, double, double\)

Split this owner through the native SCAD command route.

```csharp
public static void Split(this ComWrapper<IScadApiObject> source, double x, double y)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_Transform_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__System_Double_System_Double_System_Double_System_Double_System_Double_"></a> Transform\(ComWrapper<IScadApiObject\>, double, double, double, double, double\)

Rotate around the local-XY pivot (radians, positive CCW), then translate. One changed owner with its parts is one Undo step; unchanged geometry preserves Redo. Call UpdateGeometry to publish.

```csharp
public static void Transform(this ComWrapper<IScadApiObject> source, double pivotX, double pivotY, double deltaX, double deltaY, double angle)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`pivotX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`pivotY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`deltaX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`deltaY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_Trim_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__System_Double_System_Double_"></a> Trim\(ComWrapper<IScadApiObject\>, double, double\)

Trim this owner through the native SCAD command route.

```csharp
public static void Trim(this ComWrapper<IScadApiObject> source, double x, double y)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAcceptExport_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAcceptExport\(ComWrapper<IScadApiObject\>, out TResultStatus\)

```csharp
public static void TryAcceptExport(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsAngularDimension_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsAngularDimension\(ComWrapper<IScadApiObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiAngularDimension> TryAsAngularDimension(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiAngularDimension](SCADAPI.Model.IScadApiAngularDimension.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsArc_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsArc\(ComWrapper<IScadApiObject\>, out TResultStatus\)

Return a arc view, or an IsNull wrapper with success for another live kind. Return the status without throwing for API errors.

```csharp
public static ComWrapper<IScadApiArc> TryAsArc(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiArc](SCADAPI.Model.IScadApiArc.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsBlockInstance_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsBlockInstance\(ComWrapper<IScadApiObject\>, out TResultStatus\)

Try to return a geometric block-insertion view and preserve the status.

```csharp
public static ComWrapper<IScadApiBlockInstance> TryAsBlockInstance(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiBlockInstance](SCADAPI.Model.IScadApiBlockInstance.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsChamfer_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsChamfer\(ComWrapper<IScadApiObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiChamfer> TryAsChamfer(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiChamfer](SCADAPI.Model.IScadApiChamfer.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsCircle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsCircle\(ComWrapper<IScadApiObject\>, out TResultStatus\)

Return a circle view, or an IsNull wrapper with success for another live kind. Return the status without throwing for API errors.

```csharp
public static ComWrapper<IScadApiCircle> TryAsCircle(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiCircle](SCADAPI.Model.IScadApiCircle.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsDatum_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsDatum\(ComWrapper<IScadApiObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiDatum> TryAsDatum(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsFillet_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsFillet\(ComWrapper<IScadApiObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiFillet> TryAsFillet(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiFillet](SCADAPI.Model.IScadApiFillet.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsFunctionProfile_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsFunctionProfile\(ComWrapper<IScadApiObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiFunctionProfile> TryAsFunctionProfile(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiFunctionProfile](SCADAPI.Model.IScadApiFunctionProfile.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsHatch_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsHatch\(ComWrapper<IScadApiObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiHatch> TryAsHatch(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiHatch](SCADAPI.Model.IScadApiHatch.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsLeader_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsLeader\(ComWrapper<IScadApiObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiLeader> TryAsLeader(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeader](SCADAPI.Model.IScadApiLeader.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsLine_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsLine\(ComWrapper<IScadApiObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiLine> TryAsLine(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLine](SCADAPI.Model.IScadApiLine.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsLinearDimension_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsLinearDimension\(ComWrapper<IScadApiObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiLinearDimension> TryAsLinearDimension(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLinearDimension](SCADAPI.Model.IScadApiLinearDimension.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsPoint\(ComWrapper<IScadApiObject\>, out TResultStatus\)

Return a point view, or an IsNull wrapper with success for another live kind. Return the status without throwing for API errors.

```csharp
public static ComWrapper<IScadApiPoint> TryAsPoint(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiPoint](SCADAPI.Model.IScadApiPoint.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsProfile_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsProfile\(ComWrapper<IScadApiObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiProfile> TryAsProfile(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiProfile](SCADAPI.Model.IScadApiProfile.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsRadialDimension_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsRadialDimension\(ComWrapper<IScadApiObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiRadialDimension> TryAsRadialDimension(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRadialDimension](SCADAPI.Model.IScadApiRadialDimension.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsRectangle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsRectangle\(ComWrapper<IScadApiObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiRectangle> TryAsRectangle(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRectangle](SCADAPI.Model.IScadApiRectangle.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsRoughness_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsRoughness\(ComWrapper<IScadApiObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiRoughness> TryAsRoughness(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughness](SCADAPI.Model.IScadApiRoughness.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsSection_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsSection\(ComWrapper<IScadApiObject\>, out TResultStatus\)

Return the AsSection result and its native status.

```csharp
public static ComWrapper<IScadApiSection> TryAsSection(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsSectionLabel_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsSectionLabel\(ComWrapper<IScadApiObject\>, out TResultStatus\)

Return the AsSectionLabel result and its native status.

```csharp
public static ComWrapper<IScadApiSectionLabel> TryAsSectionLabel(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsSpiral_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsSpiral\(ComWrapper<IScadApiObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiSpiral> TryAsSpiral(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpiral](SCADAPI.Model.IScadApiSpiral.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsSpline_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsSpline\(ComWrapper<IScadApiObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiSpline> TryAsSpline(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSpline](SCADAPI.Model.IScadApiSpline.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsTable_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsTable\(ComWrapper<IScadApiObject\>, out TResultStatus\)

Return the AsTable result and its native status.

```csharp
public static ComWrapper<IScadApiTable> TryAsTable(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsText_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsText\(ComWrapper<IScadApiObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiText> TryAsText(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiText](SCADAPI.Model.IScadApiText.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryAsToleranceFrame_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsToleranceFrame\(ComWrapper<IScadApiObject\>, out TResultStatus\)

```csharp
public static ComWrapper<IScadApiToleranceFrame> TryAsToleranceFrame(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrame](SCADAPI.Model.IScadApiToleranceFrame.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryExplode_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryExplode\(ComWrapper<IScadApiObject\>, out TResultStatus\)

```csharp
public static void TryExplode(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryGetExportInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetExportInfo\(ComWrapper<IScadApiObject\>, out TResultStatus\)

```csharp
public static TScadApiObjectExportInfo TryGetExportInfo(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiObjectExportInfo](SCADAPI.Model.TScadApiObjectExportInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadApiObject\>, out TResultStatus\)

```csharp
public static TScadApiObjectInfo TryGetInfo(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiObjectInfo](SCADAPI.Model.TScadApiObjectInfo.md)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryGetPmi_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetPmi\(ComWrapper<IScadApiObject\>, out TResultStatus\)

Try to take a snapshot of this annotation as PMI and preserve the status.

```csharp
public static ComWrapper<ICamApiPmi> TryGetPmi(this ComWrapper<IScadApiObject> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamApiPmi](CAMAPI.Pmi.ICamApiPmi.md)\>

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryMirror_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryMirror\(ComWrapper<IScadApiObject\>, double, double, double, double, out TResultStatus\)

```csharp
public static void TryMirror(this ComWrapper<IScadApiObject> source, double x1, double y1, double x2, double y2, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryOffset_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryOffset\(ComWrapper<IScadApiObject\>, double, out TResultStatus\)

```csharp
public static void TryOffset(this ComWrapper<IScadApiObject> source, double distance, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`distance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TrySplit_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySplit\(ComWrapper<IScadApiObject\>, double, double, out TResultStatus\)

```csharp
public static void TrySplit(this ComWrapper<IScadApiObject> source, double x, double y, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryTransform_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__System_Double_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryTransform\(ComWrapper<IScadApiObject\>, double, double, double, double, double, out TResultStatus\)

```csharp
public static void TryTransform(this ComWrapper<IScadApiObject> source, double pivotX, double pivotY, double deltaX, double deltaY, double angle, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`pivotX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`pivotY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`deltaX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`deltaY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadObjectHelper_TryTrim_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiObject__System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TryTrim\(ComWrapper<IScadApiObject\>, double, double, out TResultStatus\)

```csharp
public static void TryTrim(this ComWrapper<IScadApiObject> source, double x, double y, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiObject](SCADAPI.Model.IScadApiObject.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

