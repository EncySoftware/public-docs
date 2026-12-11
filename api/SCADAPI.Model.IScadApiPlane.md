# <a id="SCADAPI_Model_IScadApiPlane"></a> Interface IScadApiPlane

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[Guid("A606B18F-16D2-470E-9721-E30C6CE0A38C")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadApiPlane
```

## Properties

### <a id="SCADAPI_Model_IScadApiPlane_Matrix"></a> Matrix

```csharp
TST3DMatrix Matrix { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="SCADAPI_Model_IScadApiPlane_Name"></a> Name

```csharp
string Name { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiPlane_SnapEnabled"></a> SnapEnabled

```csharp
bool SnapEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiPlane_Visible"></a> Visible

```csharp
bool Visible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="SCADAPI_Model_IScadApiPlane_AddAngularDimension_SCADAPI_Model_TScadApiAngularDimensionGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> AddAngularDimension\(TScadApiAngularDimensionGeometry, out TResultStatus\)

```csharp
IScadApiObject AddAngularDimension(TScadApiAngularDimensionGeometry Geometry, out TResultStatus Status)
```

#### Parameters

`Geometry` [TScadApiAngularDimensionGeometry](SCADAPI.Model.TScadApiAngularDimensionGeometry.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddArc_System_Double_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddArc\(double, double, double, double, double, out TResultStatus\)

```csharp
IScadApiObject AddArc(double CenterX, double CenterY, double Radius, double StartAngle, double SweepAngle, out TResultStatus Status)
```

#### Parameters

`CenterX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CenterY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`SweepAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddBlock_SCADAPI_Model_IScadApiBlockBuilder_System_String_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddBlock\(IScadApiBlockBuilder, string, double, double, out TResultStatus\)

```csharp
IScadApiObject AddBlock(IScadApiBlockBuilder Builder, string Name, double BaseX, double BaseY, out TResultStatus Status)
```

#### Parameters

`Builder` [IScadApiBlockBuilder](SCADAPI.Model.IScadApiBlockBuilder.md)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`BaseX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`BaseY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddChamfer_System_Int64_System_Int64_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddChamfer\(long, long, double, double, double, out TResultStatus\)

```csharp
IScadApiObject AddChamfer(long FirstId, long SecondId, double X, double Y, double Size, out TResultStatus Status)
```

#### Parameters

`FirstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`SecondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Size` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddCircle_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddCircle\(double, double, double, out TResultStatus\)

```csharp
IScadApiObject AddCircle(double CenterX, double CenterY, double Radius, out TResultStatus Status)
```

#### Parameters

`CenterX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CenterY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddConstraint_SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> AddConstraint\(TScadApiLinkKind, long, long, out TResultStatus\)

```csharp
IScadApiLink AddConstraint(TScadApiLinkKind Kind, long FirstId, long SecondId, out TResultStatus Status)
```

#### Parameters

`Kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`FirstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`SecondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiLink](SCADAPI.Model.IScadApiLink.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddCreationLink_SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int32_System_Int64_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> AddCreationLink\(TScadApiLinkKind, long, int, long, int, out TResultStatus\)

```csharp
IScadApiLink AddCreationLink(TScadApiLinkKind Kind, long FirstId, int FirstPoint, long SecondId, int SecondPoint, out TResultStatus Status)
```

#### Parameters

`Kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`FirstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`FirstPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`SecondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`SecondPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiLink](SCADAPI.Model.IScadApiLink.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddDatum_SCADAPI_Model_IScadApiDatumParameters_CAMAPI_ResultStatus_TResultStatus__"></a> AddDatum\(IScadApiDatumParameters, out TResultStatus\)

```csharp
IScadApiObject AddDatum(IScadApiDatumParameters Parameters, out TResultStatus Status)
```

#### Parameters

`Parameters` [IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddFillet_System_Int64_System_Int64_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddFillet\(long, long, double, double, double, out TResultStatus\)

```csharp
IScadApiObject AddFillet(long FirstId, long SecondId, double X, double Y, double Size, out TResultStatus Status)
```

#### Parameters

`FirstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`SecondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Size` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddFunctionProfile_System_String_System_String_System_Double_System_Double_System_Int32_System_Boolean_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddFunctionProfile\(string, string, double, double, int, bool, double, double, double, out TResultStatus\)

```csharp
IScadApiObject AddFunctionProfile(string ExpressionX, string ExpressionY, double ArgumentMinimum, double ArgumentMaximum, int Steps, bool Polar, double InsertX, double InsertY, double Rotation, out TResultStatus Status)
```

#### Parameters

`ExpressionX` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExpressionY` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ArgumentMinimum` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ArgumentMaximum` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Steps` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Polar` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`InsertX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`InsertY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Rotation` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddHatch_SCADAPI_Model_TScadApiHatchGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> AddHatch\(TScadApiHatchGeometry, out TResultStatus\)

```csharp
IScadApiObject AddHatch(TScadApiHatchGeometry Geometry, out TResultStatus Status)
```

#### Parameters

`Geometry` [TScadApiHatchGeometry](SCADAPI.Model.TScadApiHatchGeometry.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddLeader_SCADAPI_Model_IScadApiLeaderParameters_CAMAPI_ResultStatus_TResultStatus__"></a> AddLeader\(IScadApiLeaderParameters, out TResultStatus\)

```csharp
IScadApiObject AddLeader(IScadApiLeaderParameters Parameters, out TResultStatus Status)
```

#### Parameters

`Parameters` [IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddLine_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddLine\(double, double, double, double, out TResultStatus\)

```csharp
IScadApiObject AddLine(double X1, double Y1, double X2, double Y2, out TResultStatus Status)
```

#### Parameters

`X1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`X2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddLinearDimension_SCADAPI_Model_TScadApiLinearDimensionGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> AddLinearDimension\(TScadApiLinearDimensionGeometry, out TResultStatus\)

```csharp
IScadApiObject AddLinearDimension(TScadApiLinearDimensionGeometry Geometry, out TResultStatus Status)
```

#### Parameters

`Geometry` [TScadApiLinearDimensionGeometry](SCADAPI.Model.TScadApiLinearDimensionGeometry.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddLock_SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> AddLock\(TScadApiLinkKind, long, int, out TResultStatus\)

```csharp
IScadApiLink AddLock(TScadApiLinkKind Kind, long ObjectId, int Point, out TResultStatus Status)
```

#### Parameters

`Kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`ObjectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Point` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiLink](SCADAPI.Model.IScadApiLink.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddPoint_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddPoint\(double, double, out TResultStatus\)

```csharp
IScadApiObject AddPoint(double X, double Y, out TResultStatus Status)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddProfile_SCADAPI_Model_IScadApiProfileGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> AddProfile\(IScadApiProfileGeometry, out TResultStatus\)

```csharp
IScadApiObject AddProfile(IScadApiProfileGeometry Geometry, out TResultStatus Status)
```

#### Parameters

`Geometry` [IScadApiProfileGeometry](SCADAPI.Model.IScadApiProfileGeometry.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddRadialDimension_SCADAPI_Model_TScadApiRadialDimensionGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> AddRadialDimension\(TScadApiRadialDimensionGeometry, out TResultStatus\)

```csharp
IScadApiObject AddRadialDimension(TScadApiRadialDimensionGeometry Geometry, out TResultStatus Status)
```

#### Parameters

`Geometry` [TScadApiRadialDimensionGeometry](SCADAPI.Model.TScadApiRadialDimensionGeometry.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddRectangle_System_Double_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddRectangle\(double, double, double, double, double, out TResultStatus\)

```csharp
IScadApiObject AddRectangle(double X, double Y, double Width, double Height, double Angle, out TResultStatus Status)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Height` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddRoughness_SCADAPI_Model_IScadApiRoughnessParameters_CAMAPI_ResultStatus_TResultStatus__"></a> AddRoughness\(IScadApiRoughnessParameters, out TResultStatus\)

```csharp
IScadApiObject AddRoughness(IScadApiRoughnessParameters Parameters, out TResultStatus Status)
```

#### Parameters

`Parameters` [IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddSection_SCADAPI_Model_IScadApiSectionParameters_CAMAPI_ResultStatus_TResultStatus__"></a> AddSection\(IScadApiSectionParameters, out TResultStatus\)

```csharp
IScadApiObject AddSection(IScadApiSectionParameters Parameters, out TResultStatus Status)
```

#### Parameters

`Parameters` [IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddSectionLabel_SCADAPI_Model_IScadApiSectionLabelParameters_CAMAPI_ResultStatus_TResultStatus__"></a> AddSectionLabel\(IScadApiSectionLabelParameters, out TResultStatus\)

```csharp
IScadApiObject AddSectionLabel(IScadApiSectionLabelParameters Parameters, out TResultStatus Status)
```

#### Parameters

`Parameters` [IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddSpiral_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Int32_System_Boolean_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddSpiral\(double, double, double, double, double, double, int, bool, double, out TResultStatus\)

```csharp
IScadApiObject AddSpiral(double CenterX, double CenterY, double StartX, double StartY, double EndX, double EndY, int Loops, bool CounterClockwise, double Deviation, out TResultStatus Status)
```

#### Parameters

`CenterX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CenterY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`EndX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`EndY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Loops` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`CounterClockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Deviation` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddSpline_SCADAPI_Model_IScadApiSplineGeometry_System_Boolean_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddSpline\(IScadApiSplineGeometry, bool, double, double, double, out TResultStatus\)

```csharp
IScadApiObject AddSpline(IScadApiSplineGeometry Geometry, bool Closed, double ApproximationTolerance, double InAngle, double OutAngle, out TResultStatus Status)
```

#### Parameters

`Geometry` [IScadApiSplineGeometry](SCADAPI.Model.IScadApiSplineGeometry.md)

`Closed` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ApproximationTolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`InAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`OutAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddTable_SCADAPI_Model_IScadApiTableParameters_CAMAPI_ResultStatus_TResultStatus__"></a> AddTable\(IScadApiTableParameters, out TResultStatus\)

```csharp
IScadApiObject AddTable(IScadApiTableParameters Parameters, out TResultStatus Status)
```

#### Parameters

`Parameters` [IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddText_SCADAPI_Model_IScadApiTextParameters_CAMAPI_ResultStatus_TResultStatus__"></a> AddText\(IScadApiTextParameters, out TResultStatus\)

```csharp
IScadApiObject AddText(IScadApiTextParameters Parameters, out TResultStatus Status)
```

#### Parameters

`Parameters` [IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_AddToleranceFrame_SCADAPI_Model_IScadApiToleranceFrameParameters_CAMAPI_ResultStatus_TResultStatus__"></a> AddToleranceFrame\(IScadApiToleranceFrameParameters, out TResultStatus\)

```csharp
IScadApiObject AddToleranceFrame(IScadApiToleranceFrameParameters Parameters, out TResultStatus Status)
```

#### Parameters

`Parameters` [IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_CopyObject_System_Int64_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> CopyObject\(long, string, out TResultStatus\)

```csharp
IScadApiObject CopyObject(long Id, string Name, out TResultStatus Status)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_CreateBlockBuilder_CAMAPI_ResultStatus_TResultStatus__"></a> CreateBlockBuilder\(out TResultStatus\)

```csharp
IScadApiBlockBuilder CreateBlockBuilder(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiBlockBuilder](SCADAPI.Model.IScadApiBlockBuilder.md)

### <a id="SCADAPI_Model_IScadApiPlane_CreateDatumParameters_CAMAPI_ResultStatus_TResultStatus__"></a> CreateDatumParameters\(out TResultStatus\)

```csharp
IScadApiDatumParameters CreateDatumParameters(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)

### <a id="SCADAPI_Model_IScadApiPlane_CreateLeaderParameters_CAMAPI_ResultStatus_TResultStatus__"></a> CreateLeaderParameters\(out TResultStatus\)

```csharp
IScadApiLeaderParameters CreateLeaderParameters(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)

### <a id="SCADAPI_Model_IScadApiPlane_CreateProfileGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> CreateProfileGeometry\(out TResultStatus\)

```csharp
IScadApiProfileGeometry CreateProfileGeometry(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiProfileGeometry](SCADAPI.Model.IScadApiProfileGeometry.md)

### <a id="SCADAPI_Model_IScadApiPlane_CreateRoughnessParameters_CAMAPI_ResultStatus_TResultStatus__"></a> CreateRoughnessParameters\(out TResultStatus\)

```csharp
IScadApiRoughnessParameters CreateRoughnessParameters(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)

### <a id="SCADAPI_Model_IScadApiPlane_CreateSectionLabelParameters_CAMAPI_ResultStatus_TResultStatus__"></a> CreateSectionLabelParameters\(out TResultStatus\)

```csharp
IScadApiSectionLabelParameters CreateSectionLabelParameters(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)

### <a id="SCADAPI_Model_IScadApiPlane_CreateSectionParameters_CAMAPI_ResultStatus_TResultStatus__"></a> CreateSectionParameters\(out TResultStatus\)

```csharp
IScadApiSectionParameters CreateSectionParameters(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)

### <a id="SCADAPI_Model_IScadApiPlane_CreateSplineGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> CreateSplineGeometry\(out TResultStatus\)

```csharp
IScadApiSplineGeometry CreateSplineGeometry(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiSplineGeometry](SCADAPI.Model.IScadApiSplineGeometry.md)

### <a id="SCADAPI_Model_IScadApiPlane_CreateTableParameters_CAMAPI_ResultStatus_TResultStatus__"></a> CreateTableParameters\(out TResultStatus\)

```csharp
IScadApiTableParameters CreateTableParameters(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)

### <a id="SCADAPI_Model_IScadApiPlane_CreateTextParameters_CAMAPI_ResultStatus_TResultStatus__"></a> CreateTextParameters\(out TResultStatus\)

```csharp
IScadApiTextParameters CreateTextParameters(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)

### <a id="SCADAPI_Model_IScadApiPlane_CreateToleranceFrameParameters_CAMAPI_ResultStatus_TResultStatus__"></a> CreateToleranceFrameParameters\(out TResultStatus\)

```csharp
IScadApiToleranceFrameParameters CreateToleranceFrameParameters(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)

### <a id="SCADAPI_Model_IScadApiPlane_DeleteLink_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> DeleteLink\(long, out TResultStatus\)

```csharp
void DeleteLink(long LinkId, out TResultStatus Status)
```

#### Parameters

`LinkId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiPlane_DeleteObject_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> DeleteObject\(long, out TResultStatus\)

```csharp
void DeleteObject(long Id, out TResultStatus Status)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiPlane_FindLink_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> FindLink\(long, out TResultStatus\)

```csharp
IScadApiLink FindLink(long LinkId, out TResultStatus Status)
```

#### Parameters

`LinkId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiLink](SCADAPI.Model.IScadApiLink.md)

### <a id="SCADAPI_Model_IScadApiPlane_FindLinkBetween_SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int32_System_Int64_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> FindLinkBetween\(TScadApiLinkKind, long, int, long, int, out TResultStatus\)

```csharp
IScadApiLink FindLinkBetween(TScadApiLinkKind Kind, long FirstId, int FirstPoint, long SecondId, int SecondPoint, out TResultStatus Status)
```

#### Parameters

`Kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`FirstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`FirstPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`SecondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`SecondPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiLink](SCADAPI.Model.IScadApiLink.md)

### <a id="SCADAPI_Model_IScadApiPlane_FindObject_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> FindObject\(long, out TResultStatus\)

```csharp
IScadApiObject FindObject(long Id, out TResultStatus Status)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_GetInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetInfo\(out TResultStatus\)

```csharp
TScadApiPlaneInfo GetInfo(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiPlaneInfo](SCADAPI.Model.TScadApiPlaneInfo.md)

### <a id="SCADAPI_Model_IScadApiPlane_GetLink_System_Int64_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetLink\(long, int, out TResultStatus\)

```csharp
IScadApiLink GetLink(long ObjectId, int Index, out TResultStatus Status)
```

#### Parameters

`ObjectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiLink](SCADAPI.Model.IScadApiLink.md)

### <a id="SCADAPI_Model_IScadApiPlane_GetLinkCount_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> GetLinkCount\(long, out TResultStatus\)

```csharp
int GetLinkCount(long ObjectId, out TResultStatus Status)
```

#### Parameters

`ObjectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_Model_IScadApiPlane_GetObject_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetObject\(int, out TResultStatus\)

```csharp
IScadApiObject GetObject(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiPlane_GetObjectCount_CAMAPI_ResultStatus_TResultStatus__"></a> GetObjectCount\(out TResultStatus\)

```csharp
int GetObjectCount(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

