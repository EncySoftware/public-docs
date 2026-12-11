# <a id="CAMIPC_ViewPort_ICamIpcViewPort"></a> Interface ICamIpcViewPort

Namespace: [CAMIPC.ViewPort](CAMIPC.ViewPort.md)  
Assembly: CAMIPC.ViewPort.dll  

```csharp
[Guid("4B9B076D-2519-4DCA-8E96-024948D7D2FC")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcViewPort
```

## Methods

### <a id="CAMIPC_ViewPort_ICamIpcViewPort_GetCube_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCube\(ref TExecuteContext\)

```csharp
ICamIpcViewCube GetCube(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcViewCube](CAMIPC.ViewCube.ICamIpcViewCube.md)

### <a id="CAMIPC_ViewPort_ICamIpcViewPort_GetCurrentViewVector_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCurrentViewVector\(ref TExecuteContext\)

```csharp
TST3DPoint GetCurrentViewVector(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_ViewPort_ICamIpcViewPort_GetMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMatrix\(ref TExecuteContext\)

```csharp
TST3DMatrix GetMatrix(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_ViewPort_ICamIpcViewPort_GetScaleFactor_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetScaleFactor\(ref TExecuteContext\)

```csharp
double GetScaleFactor(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ViewPort_ICamIpcViewPort_GetViewBox_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetViewBox\(ref TExecuteContext\)

```csharp
TST2DBox GetViewBox(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TST2DBox](STTypes.TST2DBox.md)

### <a id="CAMIPC_ViewPort_ICamIpcViewPort_GetViewMode_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetViewMode\(ref TExecuteContext\)

```csharp
TViewPortViewMode GetViewMode(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TViewPortViewMode](CAMAPI.ViewPort.TViewPortViewMode.md)

### <a id="CAMIPC_ViewPort_ICamIpcViewPort_PickGeometryNodes_System_IntPtr_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> PickGeometryNodes\(nint, int, ref TExecuteContext\)

```csharp
ICamIpcGeometryPickResult PickGeometryNodes(nint Points, int PointCount, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Points` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`PointCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcGeometryPickResult](CAMIPC.ViewPort.ICamIpcGeometryPickResult.md)

### <a id="CAMIPC_ViewPort_ICamIpcViewPort_SaveFaceMap_System_String_STTypes_TST3DMatrix_STTypes_TST2DBox_System_Int32_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> SaveFaceMap\(string, TST3DMatrix, TST2DBox, int, int, ref TExecuteContext\)

```csharp
void SaveFaceMap(string FileName, TST3DMatrix Matrix, TST2DBox ViewBox, int Width, int Height, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ViewBox` [TST2DBox](STTypes.TST2DBox.md)

`Width` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Height` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ViewPort_ICamIpcViewPort_ScreenToWorld_STTypes_TST2IPoint_System_Boolean_STTypes_TST3DPoint__CAMIPC_ExecuteContext_TExecuteContext__"></a> ScreenToWorld\(TST2IPoint, bool, out TST3DPoint, ref TExecuteContext\)

```csharp
bool ScreenToWorld(TST2IPoint ScreenPoint, bool UseSnap, out TST3DPoint WorldPoint, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ScreenPoint` [TST2IPoint](STTypes.TST2IPoint.md)

`UseSnap` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`WorldPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ViewPort_ICamIpcViewPort_SetMatrix_STTypes_TST3DMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetMatrix\(TST3DMatrix, ref TExecuteContext\)

```csharp
void SetMatrix(TST3DMatrix Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ViewPort_ICamIpcViewPort_SetMatrixFluently_STTypes_TST3DMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetMatrixFluently\(TST3DMatrix, ref TExecuteContext\)

```csharp
void SetMatrixFluently(TST3DMatrix Matrix, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ViewPort_ICamIpcViewPort_SetViewBox_STTypes_TST2DBox_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetViewBox\(TST2DBox, ref TExecuteContext\)

```csharp
void SetViewBox(TST2DBox Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [TST2DBox](STTypes.TST2DBox.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ViewPort_ICamIpcViewPort_SetViewBoxFluently_STTypes_TST2DBox_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetViewBoxFluently\(TST2DBox, ref TExecuteContext\)

```csharp
void SetViewBoxFluently(TST2DBox Box, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Box` [TST2DBox](STTypes.TST2DBox.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ViewPort_ICamIpcViewPort_ShowValueEditor_STTypes_TST3DPoint_System_Double_System_String_CAMIPC_EventHandler_ICamIpcEventHandler_CAMIPC_EventHandler_ICamIpcEventListener_CAMIPC_ExecuteContext_TExecuteContext__"></a> ShowValueEditor\(TST3DPoint, double, string, ICamIpcEventHandler, ICamIpcEventListener, ref TExecuteContext\)

```csharp
void ShowValueEditor(TST3DPoint Point, double InitialValue, string HandlerIdent, ICamIpcEventHandler Handler, ICamIpcEventListener Listener, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Point` [TST3DPoint](STTypes.TST3DPoint.md)

`InitialValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Handler` [ICamIpcEventHandler](CAMIPC.EventHandler.ICamIpcEventHandler.md)

`Listener` [ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ViewPort_ICamIpcViewPort_ZoomAll_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> ZoomAll\(bool, ref TExecuteContext\)

```csharp
void ZoomAll(bool Fluently, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Fluently` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ViewPort_ICamIpcViewPort_ZoomToBox_STTypes_TST3DBox_System_Double_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> ZoomToBox\(TST3DBox, double, bool, ref TExecuteContext\)

```csharp
void ZoomToBox(TST3DBox Box, double MarginPercent, bool Fluently, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Box` [TST3DBox](STTypes.TST3DBox.md)

`MarginPercent` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Fluently` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

