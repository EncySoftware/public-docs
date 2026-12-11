# <a id="SCADAPI_Model_IScadApiModel"></a> Interface IScadApiModel

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[Guid("5E4318F9-81F5-4F1E-860C-8697E1663492")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadApiModel
```

## Methods

### <a id="SCADAPI_Model_IScadApiModel_AcceptExport_CAMAPI_ResultStatus_TResultStatus__"></a> AcceptExport\(out TResultStatus\)

```csharp
void AcceptExport(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiModel_AddLayer_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> AddLayer\(string, out TResultStatus\)

```csharp
TScadApiLayerInfo AddLayer(string Name, out TResultStatus Status)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiLayerInfo](SCADAPI.Model.TScadApiLayerInfo.md)

### <a id="SCADAPI_Model_IScadApiModel_AddPlane_System_String_STTypes_TST3DMatrix_CAMAPI_ResultStatus_TResultStatus__"></a> AddPlane\(string, TST3DMatrix, out TResultStatus\)

```csharp
IScadApiPlane AddPlane(string Name, TST3DMatrix Matrix, out TResultStatus Status)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)

### <a id="SCADAPI_Model_IScadApiModel_AddSpaceCurve_SCADAPI_Model_IScadApiSpaceCurveChain_CAMAPI_ResultStatus_TResultStatus__"></a> AddSpaceCurve\(IScadApiSpaceCurveChain, out TResultStatus\)

```csharp
IScadApiSpaceCurve AddSpaceCurve(IScadApiSpaceCurveChain Chain, out TResultStatus Status)
```

#### Parameters

`Chain` [IScadApiSpaceCurveChain](SCADAPI.Model.IScadApiSpaceCurveChain.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiSpaceCurve](SCADAPI.Model.IScadApiSpaceCurve.md)

### <a id="SCADAPI_Model_IScadApiModel_AddSpaceCurveSegment_SCADAPI_Model_IScadApiSpaceCurveSegment_CAMAPI_ResultStatus_TResultStatus__"></a> AddSpaceCurveSegment\(IScadApiSpaceCurveSegment, out TResultStatus\)

```csharp
IScadApiSpaceCurve AddSpaceCurveSegment(IScadApiSpaceCurveSegment Segment, out TResultStatus Status)
```

#### Parameters

`Segment` [IScadApiSpaceCurveSegment](SCADAPI.Model.IScadApiSpaceCurveSegment.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiSpaceCurve](SCADAPI.Model.IScadApiSpaceCurve.md)

### <a id="SCADAPI_Model_IScadApiModel_AnalyzeDrawing_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> AnalyzeDrawing\(long, out TResultStatus\)

```csharp
int AnalyzeDrawing(long PlaneId, out TResultStatus Status)
```

#### Parameters

`PlaneId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_Model_IScadApiModel_CopyPlane_System_Int64_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> CopyPlane\(long, string, out TResultStatus\)

```csharp
IScadApiPlane CopyPlane(long PlaneId, string Name, out TResultStatus Status)
```

#### Parameters

`PlaneId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)

### <a id="SCADAPI_Model_IScadApiModel_CreateSpaceCurveChain_System_String_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> CreateSpaceCurveChain\(string, double, out TResultStatus\)

```csharp
IScadApiSpaceCurveChain CreateSpaceCurveChain(string Name, double Tolerance, out TResultStatus Status)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiSpaceCurveChain](SCADAPI.Model.IScadApiSpaceCurveChain.md)

### <a id="SCADAPI_Model_IScadApiModel_CreateSpaceCurveSegment_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> CreateSpaceCurveSegment\(string, out TResultStatus\)

```csharp
IScadApiSpaceCurveSegment CreateSpaceCurveSegment(string Name, out TResultStatus Status)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiSpaceCurveSegment](SCADAPI.Model.IScadApiSpaceCurveSegment.md)

### <a id="SCADAPI_Model_IScadApiModel_CreateSpaceCurveSpan_System_String_System_Int64_System_Double_System_Double_System_Boolean_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> CreateSpaceCurveSpan\(string, long, double, double, bool, bool, out TResultStatus\)

```csharp
IScadApiSpaceCurve CreateSpaceCurveSpan(string Name, long SourceId, double StartLengthFraction, double EndLengthFraction, bool StartAtKnot, bool EndAtKnot, out TResultStatus Status)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SourceId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`StartLengthFraction` [double](https://learn.microsoft.com/dotnet/api/system.double)

`EndLengthFraction` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartAtKnot` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`EndAtKnot` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiSpaceCurve](SCADAPI.Model.IScadApiSpaceCurve.md)

### <a id="SCADAPI_Model_IScadApiModel_DeleteLayer_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> DeleteLayer\(long, out TResultStatus\)

```csharp
void DeleteLayer(long Id, out TResultStatus Status)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiModel_DeletePlane_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> DeletePlane\(long, out TResultStatus\)

```csharp
void DeletePlane(long PlaneId, out TResultStatus Status)
```

#### Parameters

`PlaneId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiModel_DeleteSpaceCurve_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> DeleteSpaceCurve\(long, out TResultStatus\)

```csharp
void DeleteSpaceCurve(long Id, out TResultStatus Status)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiModel_FindBlockDefinition_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> FindBlockDefinition\(string, out TResultStatus\)

```csharp
IScadApiBlockDefinition FindBlockDefinition(string TypeGuid, out TResultStatus Status)
```

#### Parameters

`TypeGuid` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiBlockDefinition](SCADAPI.Model.IScadApiBlockDefinition.md)

### <a id="SCADAPI_Model_IScadApiModel_FindLayer_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> FindLayer\(long, out TResultStatus\)

```csharp
TScadApiLayerInfo FindLayer(long Id, out TResultStatus Status)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiLayerInfo](SCADAPI.Model.TScadApiLayerInfo.md)

### <a id="SCADAPI_Model_IScadApiModel_FindPlane_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> FindPlane\(long, out TResultStatus\)

```csharp
IScadApiPlane FindPlane(long Id, out TResultStatus Status)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)

### <a id="SCADAPI_Model_IScadApiModel_FindSpaceCurve_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> FindSpaceCurve\(long, out TResultStatus\)

```csharp
IScadApiSpaceCurve FindSpaceCurve(long Id, out TResultStatus Status)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiSpaceCurve](SCADAPI.Model.IScadApiSpaceCurve.md)

### <a id="SCADAPI_Model_IScadApiModel_GetExportMode_CAMAPI_ResultStatus_TResultStatus__"></a> GetExportMode\(out TResultStatus\)

```csharp
TScadApiExportMode GetExportMode(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiExportMode](SCADAPI.Model.TScadApiExportMode.md)

### <a id="SCADAPI_Model_IScadApiModel_GetInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetInfo\(out TResultStatus\)

```csharp
TScadApiModelInfo GetInfo(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiModelInfo](SCADAPI.Model.TScadApiModelInfo.md)

### <a id="SCADAPI_Model_IScadApiModel_GetLayer_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetLayer\(int, out TResultStatus\)

```csharp
TScadApiLayerInfo GetLayer(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiLayerInfo](SCADAPI.Model.TScadApiLayerInfo.md)

### <a id="SCADAPI_Model_IScadApiModel_GetLayerCount_CAMAPI_ResultStatus_TResultStatus__"></a> GetLayerCount\(out TResultStatus\)

```csharp
int GetLayerCount(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_Model_IScadApiModel_GetLayerStyle_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> GetLayerStyle\(long, out TResultStatus\)

```csharp
IScadApiLayerStyle GetLayerStyle(long Id, out TResultStatus Status)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiLayerStyle](SCADAPI.Model.IScadApiLayerStyle.md)

### <a id="SCADAPI_Model_IScadApiModel_GetPlane_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetPlane\(int, out TResultStatus\)

```csharp
IScadApiPlane GetPlane(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiPlane](SCADAPI.Model.IScadApiPlane.md)

### <a id="SCADAPI_Model_IScadApiModel_GetSpaceCurve_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetSpaceCurve\(int, out TResultStatus\)

```csharp
IScadApiSpaceCurve GetSpaceCurve(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiSpaceCurve](SCADAPI.Model.IScadApiSpaceCurve.md)

### <a id="SCADAPI_Model_IScadApiModel_GetSpaceCurveCount_CAMAPI_ResultStatus_TResultStatus__"></a> GetSpaceCurveCount\(out TResultStatus\)

```csharp
int GetSpaceCurveCount(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_Model_IScadApiModel_ImportDxf_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> ImportDxf\(string, out TResultStatus\)

```csharp
void ImportDxf(string FilePath, out TResultStatus Status)
```

#### Parameters

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiModel_LoadBlockDefinition_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> LoadBlockDefinition\(string, out TResultStatus\)

```csharp
IScadApiBlockDefinition LoadBlockDefinition(string TypeGuid, out TResultStatus Status)
```

#### Parameters

`TypeGuid` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiBlockDefinition](SCADAPI.Model.IScadApiBlockDefinition.md)

### <a id="SCADAPI_Model_IScadApiModel_MovePlane_System_Int64_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> MovePlane\(long, int, out TResultStatus\)

```csharp
void MovePlane(long PlaneId, int Index, out TResultStatus Status)
```

#### Parameters

`PlaneId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiModel_SetExportMode_SCADAPI_Model_TScadApiExportMode_CAMAPI_ResultStatus_TResultStatus__"></a> SetExportMode\(TScadApiExportMode, out TResultStatus\)

```csharp
void SetExportMode(TScadApiExportMode Value, out TResultStatus Status)
```

#### Parameters

`Value` [TScadApiExportMode](SCADAPI.Model.TScadApiExportMode.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiModel_SetLayerName_System_Int64_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SetLayerName\(long, string, out TResultStatus\)

```csharp
void SetLayerName(long Id, string Name, out TResultStatus Status)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiModel_SetLayerSelectable_System_Int64_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> SetLayerSelectable\(long, bool, out TResultStatus\)

```csharp
void SetLayerSelectable(long Id, bool Value, out TResultStatus Status)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiModel_SetLayerVisible_System_Int64_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> SetLayerVisible\(long, bool, out TResultStatus\)

```csharp
void SetLayerVisible(long Id, bool Value, out TResultStatus Status)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiModel_UpdateGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> UpdateGeometry\(out TResultStatus\)

```csharp
void UpdateGeometry(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

