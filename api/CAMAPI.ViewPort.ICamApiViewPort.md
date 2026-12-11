# <a id="CAMAPI_ViewPort_ICamApiViewPort"></a> Interface ICamApiViewPort

Namespace: [CAMAPI.ViewPort](CAMAPI.ViewPort.md)  
Assembly: CAMAPI.ViewPort.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("856044DC-0487-4609-888E-CC19F053C3AE")]
public interface ICamApiViewPort
```

## Properties

### <a id="CAMAPI_ViewPort_ICamApiViewPort_Cube"></a> Cube

```csharp
ICamApiViewCube Cube { get; }
```

#### Property Value

 [ICamApiViewCube](CAMAPI.ViewCube.ICamApiViewCube.md)

### <a id="CAMAPI_ViewPort_ICamApiViewPort_CurrentViewVector"></a> CurrentViewVector

```csharp
TST3DPoint CurrentViewVector { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ViewPort_ICamApiViewPort_Matrix"></a> Matrix

```csharp
TST3DMatrix Matrix { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_ViewPort_ICamApiViewPort_ScaleFactor"></a> ScaleFactor

```csharp
double ScaleFactor { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ViewPort_ICamApiViewPort_ViewBox"></a> ViewBox

```csharp
TST2DBox ViewBox { get; set; }
```

#### Property Value

 [TST2DBox](STTypes.TST2DBox.md)

### <a id="CAMAPI_ViewPort_ICamApiViewPort_ViewManager"></a> ViewManager

```csharp
ICamApiViewManager ViewManager { get; }
```

#### Property Value

 [ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md)

### <a id="CAMAPI_ViewPort_ICamApiViewPort_ViewMode"></a> ViewMode

```csharp
TViewPortViewMode ViewMode { get; }
```

#### Property Value

 [TViewPortViewMode](CAMAPI.ViewPort.TViewPortViewMode.md)

## Methods

### <a id="CAMAPI_ViewPort_ICamApiViewPort_AddMouseHandler_CAMAPI_ViewPort_ICamApiViewPortMouseHandler_"></a> AddMouseHandler\(ICamApiViewPortMouseHandler\)

```csharp
void AddMouseHandler(ICamApiViewPortMouseHandler Handler)
```

#### Parameters

`Handler` [ICamApiViewPortMouseHandler](CAMAPI.ViewPort.ICamApiViewPortMouseHandler.md)

### <a id="CAMAPI_ViewPort_ICamApiViewPort_PickGeometryNodes_System_IntPtr_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> PickGeometryNodes\(nint, int, out TResultStatus\)

```csharp
ICamApiGeometryPickResult PickGeometryNodes(nint Points, int PointCount, out TResultStatus ResultStatus)
```

#### Parameters

`Points` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`PointCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiGeometryPickResult](CAMAPI.ViewPort.ICamApiGeometryPickResult.md)

### <a id="CAMAPI_ViewPort_ICamApiViewPort_RemoveMouseHandler_CAMAPI_ViewPort_ICamApiViewPortMouseHandler_"></a> RemoveMouseHandler\(ICamApiViewPortMouseHandler\)

```csharp
void RemoveMouseHandler(ICamApiViewPortMouseHandler Handler)
```

#### Parameters

`Handler` [ICamApiViewPortMouseHandler](CAMAPI.ViewPort.ICamApiViewPortMouseHandler.md)

### <a id="CAMAPI_ViewPort_ICamApiViewPort_SaveFaceMap_System_String_STTypes_TST3DMatrix_STTypes_TST2DBox_System_Int32_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> SaveFaceMap\(string, TST3DMatrix, TST2DBox, int, int, out TResultStatus\)

```csharp
void SaveFaceMap(string FileName, TST3DMatrix Matrix, TST2DBox ViewBox, int Width, int Height, out TResultStatus ResultStatus)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ViewBox` [TST2DBox](STTypes.TST2DBox.md)

`Width` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Height` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ViewPort_ICamApiViewPort_SaveImage_System_String_System_Int32_System_Int32_"></a> SaveImage\(string, int, int\)

```csharp
bool SaveImage(string FilePath, int Width, int Height)
```

#### Parameters

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Width` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Height` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ViewPort_ICamApiViewPort_ScreenToWorld_STTypes_TST2IPoint_System_Boolean_STTypes_TST3DPoint__CAMAPI_ResultStatus_TResultStatus__"></a> ScreenToWorld\(TST2IPoint, bool, out TST3DPoint, out TResultStatus\)

```csharp
bool ScreenToWorld(TST2IPoint ScreenPoint, bool UseSnap, out TST3DPoint WorldPoint, out TResultStatus ResultStatus)
```

#### Parameters

`ScreenPoint` [TST2IPoint](STTypes.TST2IPoint.md)

`UseSnap` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`WorldPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ViewPort_ICamApiViewPort_SetMatrixFluently_STTypes_TST3DMatrix_"></a> SetMatrixFluently\(TST3DMatrix\)

```csharp
void SetMatrixFluently(TST3DMatrix Matrix)
```

#### Parameters

`Matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_ViewPort_ICamApiViewPort_SetViewBoxFluently_STTypes_TST2DBox_"></a> SetViewBoxFluently\(TST2DBox\)

```csharp
void SetViewBoxFluently(TST2DBox Box)
```

#### Parameters

`Box` [TST2DBox](STTypes.TST2DBox.md)

### <a id="CAMAPI_ViewPort_ICamApiViewPort_ShowValueEditor_STTypes_TST3DPoint_System_Double_CAMAPI_ViewPort_ICamApiValueEditorHandler_CAMAPI_ResultStatus_TResultStatus__"></a> ShowValueEditor\(TST3DPoint, double, ICamApiValueEditorHandler, out TResultStatus\)

```csharp
void ShowValueEditor(TST3DPoint Point, double InitialValue, ICamApiValueEditorHandler Handler, out TResultStatus ResultStatus)
```

#### Parameters

`Point` [TST3DPoint](STTypes.TST3DPoint.md)

`InitialValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Handler` [ICamApiValueEditorHandler](CAMAPI.ViewPort.ICamApiValueEditorHandler.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ViewPort_ICamApiViewPort_ZoomAll_System_Boolean_"></a> ZoomAll\(bool\)

```csharp
void ZoomAll(bool Fluently)
```

#### Parameters

`Fluently` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ViewPort_ICamApiViewPort_ZoomToBox_STTypes_TST3DBox_System_Double_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> ZoomToBox\(TST3DBox, double, bool, out TResultStatus\)

```csharp
void ZoomToBox(TST3DBox Box, double MarginPercent, bool Fluently, out TResultStatus ResultStatus)
```

#### Parameters

`Box` [TST3DBox](STTypes.TST3DBox.md)

`MarginPercent` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Fluently` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

