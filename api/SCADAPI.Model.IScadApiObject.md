# <a id="SCADAPI_Model_IScadApiObject"></a> Interface IScadApiObject

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[Guid("B0DB3971-B087-4BCE-B79A-B68F35BCAF93")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadApiObject
```

## Properties

### <a id="SCADAPI_Model_IScadApiObject_Color"></a> Color

```csharp
int Color { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_Model_IScadApiObject_ColorSource"></a> ColorSource

```csharp
TScadApiStyleSource ColorSource { get; set; }
```

#### Property Value

 [TScadApiStyleSource](SCADAPI.Model.TScadApiStyleSource.md)

### <a id="SCADAPI_Model_IScadApiObject_Exportable"></a> Exportable

```csharp
bool Exportable { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiObject_LayerId"></a> LayerId

```csharp
long LayerId { get; set; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_Model_IScadApiObject_LineType"></a> LineType

```csharp
TScadApiLineType LineType { get; set; }
```

#### Property Value

 [TScadApiLineType](SCADAPI.Model.TScadApiLineType.md)

### <a id="SCADAPI_Model_IScadApiObject_LineTypeSource"></a> LineTypeSource

```csharp
TScadApiStyleSource LineTypeSource { get; set; }
```

#### Property Value

 [TScadApiStyleSource](SCADAPI.Model.TScadApiStyleSource.md)

### <a id="SCADAPI_Model_IScadApiObject_Name"></a> Name

```csharp
string Name { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiObject_Visible"></a> Visible

```csharp
bool Visible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="SCADAPI_Model_IScadApiObject_AcceptExport_CAMAPI_ResultStatus_TResultStatus__"></a> AcceptExport\(out TResultStatus\)

```csharp
void AcceptExport(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiObject_AsAngularDimension_CAMAPI_ResultStatus_TResultStatus__"></a> AsAngularDimension\(out TResultStatus\)

```csharp
IScadApiAngularDimension AsAngularDimension(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiAngularDimension](SCADAPI.Model.IScadApiAngularDimension.md)

### <a id="SCADAPI_Model_IScadApiObject_AsArc_CAMAPI_ResultStatus_TResultStatus__"></a> AsArc\(out TResultStatus\)

```csharp
IScadApiArc AsArc(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiArc](SCADAPI.Model.IScadApiArc.md)

### <a id="SCADAPI_Model_IScadApiObject_AsBlockInstance_CAMAPI_ResultStatus_TResultStatus__"></a> AsBlockInstance\(out TResultStatus\)

```csharp
IScadApiBlockInstance AsBlockInstance(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiBlockInstance](SCADAPI.Model.IScadApiBlockInstance.md)

### <a id="SCADAPI_Model_IScadApiObject_AsChamfer_CAMAPI_ResultStatus_TResultStatus__"></a> AsChamfer\(out TResultStatus\)

```csharp
IScadApiChamfer AsChamfer(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiChamfer](SCADAPI.Model.IScadApiChamfer.md)

### <a id="SCADAPI_Model_IScadApiObject_AsCircle_CAMAPI_ResultStatus_TResultStatus__"></a> AsCircle\(out TResultStatus\)

```csharp
IScadApiCircle AsCircle(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiCircle](SCADAPI.Model.IScadApiCircle.md)

### <a id="SCADAPI_Model_IScadApiObject_AsDatum_CAMAPI_ResultStatus_TResultStatus__"></a> AsDatum\(out TResultStatus\)

```csharp
IScadApiDatum AsDatum(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)

### <a id="SCADAPI_Model_IScadApiObject_AsFillet_CAMAPI_ResultStatus_TResultStatus__"></a> AsFillet\(out TResultStatus\)

```csharp
IScadApiFillet AsFillet(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiFillet](SCADAPI.Model.IScadApiFillet.md)

### <a id="SCADAPI_Model_IScadApiObject_AsFunctionProfile_CAMAPI_ResultStatus_TResultStatus__"></a> AsFunctionProfile\(out TResultStatus\)

```csharp
IScadApiFunctionProfile AsFunctionProfile(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiFunctionProfile](SCADAPI.Model.IScadApiFunctionProfile.md)

### <a id="SCADAPI_Model_IScadApiObject_AsHatch_CAMAPI_ResultStatus_TResultStatus__"></a> AsHatch\(out TResultStatus\)

```csharp
IScadApiHatch AsHatch(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiHatch](SCADAPI.Model.IScadApiHatch.md)

### <a id="SCADAPI_Model_IScadApiObject_AsLeader_CAMAPI_ResultStatus_TResultStatus__"></a> AsLeader\(out TResultStatus\)

```csharp
IScadApiLeader AsLeader(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiLeader](SCADAPI.Model.IScadApiLeader.md)

### <a id="SCADAPI_Model_IScadApiObject_AsLine_CAMAPI_ResultStatus_TResultStatus__"></a> AsLine\(out TResultStatus\)

```csharp
IScadApiLine AsLine(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiLine](SCADAPI.Model.IScadApiLine.md)

### <a id="SCADAPI_Model_IScadApiObject_AsLinearDimension_CAMAPI_ResultStatus_TResultStatus__"></a> AsLinearDimension\(out TResultStatus\)

```csharp
IScadApiLinearDimension AsLinearDimension(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiLinearDimension](SCADAPI.Model.IScadApiLinearDimension.md)

### <a id="SCADAPI_Model_IScadApiObject_AsPoint_CAMAPI_ResultStatus_TResultStatus__"></a> AsPoint\(out TResultStatus\)

```csharp
IScadApiPoint AsPoint(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiPoint](SCADAPI.Model.IScadApiPoint.md)

### <a id="SCADAPI_Model_IScadApiObject_AsProfile_CAMAPI_ResultStatus_TResultStatus__"></a> AsProfile\(out TResultStatus\)

```csharp
IScadApiProfile AsProfile(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiProfile](SCADAPI.Model.IScadApiProfile.md)

### <a id="SCADAPI_Model_IScadApiObject_AsRadialDimension_CAMAPI_ResultStatus_TResultStatus__"></a> AsRadialDimension\(out TResultStatus\)

```csharp
IScadApiRadialDimension AsRadialDimension(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiRadialDimension](SCADAPI.Model.IScadApiRadialDimension.md)

### <a id="SCADAPI_Model_IScadApiObject_AsRectangle_CAMAPI_ResultStatus_TResultStatus__"></a> AsRectangle\(out TResultStatus\)

```csharp
IScadApiRectangle AsRectangle(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiRectangle](SCADAPI.Model.IScadApiRectangle.md)

### <a id="SCADAPI_Model_IScadApiObject_AsRoughness_CAMAPI_ResultStatus_TResultStatus__"></a> AsRoughness\(out TResultStatus\)

```csharp
IScadApiRoughness AsRoughness(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiRoughness](SCADAPI.Model.IScadApiRoughness.md)

### <a id="SCADAPI_Model_IScadApiObject_AsSection_CAMAPI_ResultStatus_TResultStatus__"></a> AsSection\(out TResultStatus\)

```csharp
IScadApiSection AsSection(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiSection](SCADAPI.Model.IScadApiSection.md)

### <a id="SCADAPI_Model_IScadApiObject_AsSectionLabel_CAMAPI_ResultStatus_TResultStatus__"></a> AsSectionLabel\(out TResultStatus\)

```csharp
IScadApiSectionLabel AsSectionLabel(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)

### <a id="SCADAPI_Model_IScadApiObject_AsSpiral_CAMAPI_ResultStatus_TResultStatus__"></a> AsSpiral\(out TResultStatus\)

```csharp
IScadApiSpiral AsSpiral(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiSpiral](SCADAPI.Model.IScadApiSpiral.md)

### <a id="SCADAPI_Model_IScadApiObject_AsSpline_CAMAPI_ResultStatus_TResultStatus__"></a> AsSpline\(out TResultStatus\)

```csharp
IScadApiSpline AsSpline(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiSpline](SCADAPI.Model.IScadApiSpline.md)

### <a id="SCADAPI_Model_IScadApiObject_AsTable_CAMAPI_ResultStatus_TResultStatus__"></a> AsTable\(out TResultStatus\)

```csharp
IScadApiTable AsTable(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiTable](SCADAPI.Model.IScadApiTable.md)

### <a id="SCADAPI_Model_IScadApiObject_AsText_CAMAPI_ResultStatus_TResultStatus__"></a> AsText\(out TResultStatus\)

```csharp
IScadApiText AsText(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiText](SCADAPI.Model.IScadApiText.md)

### <a id="SCADAPI_Model_IScadApiObject_AsToleranceFrame_CAMAPI_ResultStatus_TResultStatus__"></a> AsToleranceFrame\(out TResultStatus\)

```csharp
IScadApiToleranceFrame AsToleranceFrame(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiToleranceFrame](SCADAPI.Model.IScadApiToleranceFrame.md)

### <a id="SCADAPI_Model_IScadApiObject_Explode_CAMAPI_ResultStatus_TResultStatus__"></a> Explode\(out TResultStatus\)

```csharp
void Explode(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiObject_GetExportInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetExportInfo\(out TResultStatus\)

```csharp
TScadApiObjectExportInfo GetExportInfo(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiObjectExportInfo](SCADAPI.Model.TScadApiObjectExportInfo.md)

### <a id="SCADAPI_Model_IScadApiObject_GetInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetInfo\(out TResultStatus\)

```csharp
TScadApiObjectInfo GetInfo(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiObjectInfo](SCADAPI.Model.TScadApiObjectInfo.md)

### <a id="SCADAPI_Model_IScadApiObject_GetPmi_CAMAPI_ResultStatus_TResultStatus__"></a> GetPmi\(out TResultStatus\)

```csharp
ICamApiPmi GetPmi(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiPmi](CAMAPI.Pmi.ICamApiPmi.md)

### <a id="SCADAPI_Model_IScadApiObject_Mirror_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> Mirror\(double, double, double, double, out TResultStatus\)

```csharp
void Mirror(double X1, double Y1, double X2, double Y2, out TResultStatus Status)
```

#### Parameters

`X1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`X2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiObject_Offset_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> Offset\(double, out TResultStatus\)

```csharp
void Offset(double Distance, out TResultStatus Status)
```

#### Parameters

`Distance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiObject_Split_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> Split\(double, double, out TResultStatus\)

```csharp
void Split(double X, double Y, out TResultStatus Status)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiObject_Transform_System_Double_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> Transform\(double, double, double, double, double, out TResultStatus\)

```csharp
void Transform(double PivotX, double PivotY, double DeltaX, double DeltaY, double Angle, out TResultStatus Status)
```

#### Parameters

`PivotX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`PivotY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`DeltaX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`DeltaY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiObject_Trim_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> Trim\(double, double, out TResultStatus\)

```csharp
void Trim(double X, double Y, out TResultStatus Status)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

