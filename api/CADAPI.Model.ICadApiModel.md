# <a id="CADAPI_Model_ICadApiModel"></a> Interface ICadApiModel

Namespace: [CADAPI.Model](CADAPI.Model.md)  
Assembly: CADAPI.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("EA20D86B-1AB2-4DA9-A56B-30AC00AF948F")]
public interface ICadApiModel
```

## Properties

### <a id="CADAPI_Model_ICadApiModel_BodyCount"></a> BodyCount

```csharp
int BodyCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADAPI_Model_ICadApiModel_FeatureCount"></a> FeatureCount

```csharp
int FeatureCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADAPI_Model_ICadApiModel_SketchCount"></a> SketchCount

```csharp
int SketchCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CADAPI_Model_ICadApiModel_AddChamfer_CAMAPI_Generic_List_IListString_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddChamfer\(IListString, double, out TResultStatus\)

```csharp
ICadApiChamferFeature AddChamfer(IListString EdgeIds, double Size, out TResultStatus ret)
```

#### Parameters

`EdgeIds` [IListString](CAMAPI.Generic.List.IListString.md)

`Size` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiChamferFeature](CADAPI.Feature.ICadApiChamferFeature.md)

### <a id="CADAPI_Model_ICadApiModel_AddDraft_CAMAPI_Generic_List_IListString_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddDraft\(IListString, double, out TResultStatus\)

```csharp
ICadApiDraftFeature AddDraft(IListString FaceIds, double Angle, out TResultStatus ret)
```

#### Parameters

`FaceIds` [IListString](CAMAPI.Generic.List.IListString.md)

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiDraftFeature](CADAPI.Feature.ICadApiDraftFeature.md)

### <a id="CADAPI_Model_ICadApiModel_AddExtrude_CADAPI_Model_ICadApiSketchFace_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddExtrude\(ICadApiSketchFace, double, out TResultStatus\)

```csharp
ICadApiExtrudeFeature AddExtrude(ICadApiSketchFace Face, double Depth, out TResultStatus ret)
```

#### Parameters

`Face` [ICadApiSketchFace](CADAPI.Model.ICadApiSketchFace.md)

`Depth` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiExtrudeFeature](CADAPI.Feature.ICadApiExtrudeFeature.md)

### <a id="CADAPI_Model_ICadApiModel_AddFillet_CAMAPI_Generic_List_IListString_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddFillet\(IListString, double, out TResultStatus\)

```csharp
ICadApiFilletFeature AddFillet(IListString EdgeIds, double Radius, out TResultStatus ret)
```

#### Parameters

`EdgeIds` [IListString](CAMAPI.Generic.List.IListString.md)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiFilletFeature](CADAPI.Feature.ICadApiFilletFeature.md)

### <a id="CADAPI_Model_ICadApiModel_AddRevolve_CADAPI_Model_ICadApiSketchFace_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddRevolve\(ICadApiSketchFace, double, double, double, double, double, double, double, out TResultStatus\)

```csharp
ICadApiRevolveFeature AddRevolve(ICadApiSketchFace Face, double AxisX, double AxisY, double AxisZ, double DirX, double DirY, double DirZ, double Angle, out TResultStatus ret)
```

#### Parameters

`Face` [ICadApiSketchFace](CADAPI.Model.ICadApiSketchFace.md)

`AxisX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`AxisY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`AxisZ` [double](https://learn.microsoft.com/dotnet/api/system.double)

`DirX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`DirY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`DirZ` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiRevolveFeature](CADAPI.Feature.ICadApiRevolveFeature.md)

### <a id="CADAPI_Model_ICadApiModel_AddSketch_System_Int32_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddSketch\(int, double, out TResultStatus\)

```csharp
ICadApiSketch AddSketch(int NormalAxis, double Offset, out TResultStatus ret)
```

#### Parameters

`NormalAxis` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Offset` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiSketch](CADAPI.Model.ICadApiSketch.md)

### <a id="CADAPI_Model_ICadApiModel_AddSketchOnFace_CADAPI_Body_ICadApiFace_CAMAPI_ResultStatus_TResultStatus__"></a> AddSketchOnFace\(ICadApiFace, out TResultStatus\)

```csharp
ICadApiSketch AddSketchOnFace(ICadApiFace Face, out TResultStatus ret)
```

#### Parameters

`Face` [ICadApiFace](CADAPI.Body.ICadApiFace.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiSketch](CADAPI.Model.ICadApiSketch.md)

### <a id="CADAPI_Model_ICadApiModel_Body_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> Body\(int, out TResultStatus\)

```csharp
ICadApiBody Body(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiBody](CADAPI.Body.ICadApiBody.md)

### <a id="CADAPI_Model_ICadApiModel_Face_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> Face\(string, out TResultStatus\)

```csharp
ICadApiFace Face(string FaceId, out TResultStatus ret)
```

#### Parameters

`FaceId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiFace](CADAPI.Body.ICadApiFace.md)

### <a id="CADAPI_Model_ICadApiModel_Feature_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> Feature\(int, out TResultStatus\)

```csharp
ICadApiFeature Feature(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiFeature](CADAPI.Feature.ICadApiFeature.md)

### <a id="CADAPI_Model_ICadApiModel_GetCamFaceFullNames_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetCamFaceFullNames\(string, out TResultStatus\)

```csharp
IListString GetCamFaceFullNames(string FaceId, out TResultStatus ret)
```

#### Parameters

`FaceId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CADAPI_Model_ICadApiModel_Save_CAMAPI_ResultStatus_TResultStatus__"></a> Save\(out TResultStatus\)

```csharp
void Save(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CADAPI_Model_ICadApiModel_Sketch_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> Sketch\(int, out TResultStatus\)

```csharp
ICadApiSketch Sketch(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiSketch](CADAPI.Model.ICadApiSketch.md)

