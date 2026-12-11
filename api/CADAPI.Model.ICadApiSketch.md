# <a id="CADAPI_Model_ICadApiSketch"></a> Interface ICadApiSketch

Namespace: [CADAPI.Model](CADAPI.Model.md)  
Assembly: CADAPI.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("A37119F2-C4CA-4EA9-AE2F-CD034E387511")]
public interface ICadApiSketch
```

## Properties

### <a id="CADAPI_Model_ICadApiSketch_ContourCount"></a> ContourCount

```csharp
int ContourCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADAPI_Model_ICadApiSketch_FaceCount"></a> FaceCount

```csharp
int FaceCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADAPI_Model_ICadApiSketch_SegmentCount"></a> SegmentCount

```csharp
int SegmentCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CADAPI_Model_ICadApiSketch_AddArc_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Boolean_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> AddArc\(double, double, double, double, double, double, double, bool, string, out TResultStatus\)

```csharp
ICadApiArc AddArc(double X1, double Y1, double X2, double Y2, double CX, double CY, double R, bool Clockwise, string Id, out TResultStatus ret)
```

#### Parameters

`X1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`X2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`R` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Clockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiArc](CADAPI.Model.ICadApiArc.md)

### <a id="CADAPI_Model_ICadApiSketch_AddArcFromCenter_System_Double_System_Double_System_Double_System_Double_System_Double_System_Boolean_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> AddArcFromCenter\(double, double, double, double, double, bool, string, out TResultStatus\)

```csharp
ICadApiArc AddArcFromCenter(double CX, double CY, double R, double StartAngle, double EndAngle, bool Clockwise, string Id, out TResultStatus ret)
```

#### Parameters

`CX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`R` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`EndAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Clockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiArc](CADAPI.Model.ICadApiArc.md)

### <a id="CADAPI_Model_ICadApiSketch_AddArcSlot_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddArcSlot\(double, double, double, double, double, double, double, double, out TResultStatus\)

```csharp
void AddArcSlot(double X1, double Y1, double X2, double Y2, double CX, double CY, double ArcR, double SlotR, out TResultStatus ret)
```

#### Parameters

`X1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`X2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ArcR` [double](https://learn.microsoft.com/dotnet/api/system.double)

`SlotR` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CADAPI_Model_ICadApiSketch_AddCircle_System_Double_System_Double_System_Double_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> AddCircle\(double, double, double, string, out TResultStatus\)

```csharp
ICadApiArc AddCircle(double CX, double CY, double R, string Id, out TResultStatus ret)
```

#### Parameters

`CX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`R` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiArc](CADAPI.Model.ICadApiArc.md)

### <a id="CADAPI_Model_ICadApiSketch_AddLine_System_Double_System_Double_System_Double_System_Double_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> AddLine\(double, double, double, double, string, out TResultStatus\)

```csharp
ICadApiLine AddLine(double X1, double Y1, double X2, double Y2, string Id, out TResultStatus ret)
```

#### Parameters

`X1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`X2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiLine](CADAPI.Model.ICadApiLine.md)

### <a id="CADAPI_Model_ICadApiSketch_AddPoint_System_Double_System_Double_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> AddPoint\(double, double, string, out TResultStatus\)

```csharp
ICadApiPoint AddPoint(double X, double Y, string Id, out TResultStatus ret)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiPoint](CADAPI.Model.ICadApiPoint.md)

### <a id="CADAPI_Model_ICadApiSketch_AddPolygon_System_Double_System_Double_System_Double_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> AddPolygon\(double, double, double, int, out TResultStatus\)

```csharp
void AddPolygon(double CX, double CY, double R, int Sides, out TResultStatus ret)
```

#### Parameters

`CX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`R` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Sides` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CADAPI_Model_ICadApiSketch_AddRectangle_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddRectangle\(double, double, double, double, out TResultStatus\)

```csharp
void AddRectangle(double X, double Y, double Width, double Height, out TResultStatus ret)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Height` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CADAPI_Model_ICadApiSketch_AddRectangleFromCenter_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddRectangleFromCenter\(double, double, double, double, out TResultStatus\)

```csharp
void AddRectangleFromCenter(double CX, double CY, double Width, double Height, out TResultStatus ret)
```

#### Parameters

`CX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Height` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CADAPI_Model_ICadApiSketch_AddRoundedRectangle_System_Double_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddRoundedRectangle\(double, double, double, double, double, out TResultStatus\)

```csharp
void AddRoundedRectangle(double X, double Y, double Width, double Height, double R, out TResultStatus ret)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Height` [double](https://learn.microsoft.com/dotnet/api/system.double)

`R` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CADAPI_Model_ICadApiSketch_AddSlot_System_Double_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddSlot\(double, double, double, double, double, out TResultStatus\)

```csharp
void AddSlot(double X1, double Y1, double X2, double Y2, double R, out TResultStatus ret)
```

#### Parameters

`X1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`X2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`R` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CADAPI_Model_ICadApiSketch_Contour_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> Contour\(int, out TResultStatus\)

```csharp
ICadApiSketchContour Contour(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiSketchContour](CADAPI.Model.ICadApiSketchContour.md)

### <a id="CADAPI_Model_ICadApiSketch_DxfLayerNames_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> DxfLayerNames\(string, out TResultStatus\)

```csharp
IListString DxfLayerNames(string FileName, out TResultStatus ret)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CADAPI_Model_ICadApiSketch_Face_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> Face\(int, out TResultStatus\)

```csharp
ICadApiSketchFace Face(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiSketchFace](CADAPI.Model.ICadApiSketchFace.md)

### <a id="CADAPI_Model_ICadApiSketch_Feature_CAMAPI_ResultStatus_TResultStatus__"></a> Feature\(out TResultStatus\)

```csharp
ICadApiFeature Feature(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiFeature](CADAPI.Feature.ICadApiFeature.md)

### <a id="CADAPI_Model_ICadApiSketch_Load_System_String_CAMAPI_Generic_List_IListString_CAMAPI_ResultStatus_TResultStatus__"></a> Load\(string, IListString, out TResultStatus\)

```csharp
void Load(string FileName, IListString Layers, out TResultStatus ret)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Layers` [IListString](CAMAPI.Generic.List.IListString.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CADAPI_Model_ICadApiSketch_Segment_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> Segment\(int, out TResultStatus\)

```csharp
ICadApiSegment Segment(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiSegment](CADAPI.Model.ICadApiSegment.md)

