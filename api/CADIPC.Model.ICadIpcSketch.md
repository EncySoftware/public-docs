# <a id="CADIPC_Model_ICadIpcSketch"></a> Interface ICadIpcSketch

Namespace: [CADIPC.Model](CADIPC.Model.md)  
Assembly: CADIPC.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("CD8F0DA7-24E1-419D-A9E0-5D4C800D3D2D")]
public interface ICadIpcSketch
```

## Methods

### <a id="CADIPC_Model_ICadIpcSketch_AddArc_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Boolean_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddArc\(double, double, double, double, double, double, double, bool, string, ref TExecuteContext\)

```csharp
ICadIpcArc AddArc(double X1, double Y1, double X2, double Y2, double CX, double CY, double R, bool Clockwise, string Id, ref TExecuteContext ExecuteContext)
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

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcArc](CADIPC.Model.ICadIpcArc.md)

### <a id="CADIPC_Model_ICadIpcSketch_AddArcFromCenter_System_Double_System_Double_System_Double_System_Double_System_Double_System_Boolean_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddArcFromCenter\(double, double, double, double, double, bool, string, ref TExecuteContext\)

```csharp
ICadIpcArc AddArcFromCenter(double CX, double CY, double R, double StartAngle, double EndAngle, bool Clockwise, string Id, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`R` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`EndAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Clockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcArc](CADIPC.Model.ICadIpcArc.md)

### <a id="CADIPC_Model_ICadIpcSketch_AddArcSlot_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddArcSlot\(double, double, double, double, double, double, double, double, ref TExecuteContext\)

```csharp
void AddArcSlot(double X1, double Y1, double X2, double Y2, double CX, double CY, double ArcR, double SlotR, ref TExecuteContext ExecuteContext)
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

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CADIPC_Model_ICadIpcSketch_AddCircle_System_Double_System_Double_System_Double_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddCircle\(double, double, double, string, ref TExecuteContext\)

```csharp
ICadIpcArc AddCircle(double CX, double CY, double R, string Id, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`R` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcArc](CADIPC.Model.ICadIpcArc.md)

### <a id="CADIPC_Model_ICadIpcSketch_AddLine_System_Double_System_Double_System_Double_System_Double_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddLine\(double, double, double, double, string, ref TExecuteContext\)

```csharp
ICadIpcLine AddLine(double X1, double Y1, double X2, double Y2, string Id, ref TExecuteContext ExecuteContext)
```

#### Parameters

`X1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`X2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcLine](CADIPC.Model.ICadIpcLine.md)

### <a id="CADIPC_Model_ICadIpcSketch_AddPoint_System_Double_System_Double_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddPoint\(double, double, string, ref TExecuteContext\)

```csharp
ICadIpcPoint AddPoint(double X, double Y, string Id, ref TExecuteContext ExecuteContext)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcPoint](CADIPC.Model.ICadIpcPoint.md)

### <a id="CADIPC_Model_ICadIpcSketch_AddPolygon_System_Double_System_Double_System_Double_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddPolygon\(double, double, double, int, ref TExecuteContext\)

```csharp
void AddPolygon(double CX, double CY, double R, int Sides, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`R` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Sides` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CADIPC_Model_ICadIpcSketch_AddRectangle_System_Double_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddRectangle\(double, double, double, double, ref TExecuteContext\)

```csharp
void AddRectangle(double X, double Y, double Width, double Height, ref TExecuteContext ExecuteContext)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Height` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CADIPC_Model_ICadIpcSketch_AddRectangleFromCenter_System_Double_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddRectangleFromCenter\(double, double, double, double, ref TExecuteContext\)

```csharp
void AddRectangleFromCenter(double CX, double CY, double Width, double Height, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Height` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CADIPC_Model_ICadIpcSketch_AddRoundedRectangle_System_Double_System_Double_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddRoundedRectangle\(double, double, double, double, double, ref TExecuteContext\)

```csharp
void AddRoundedRectangle(double X, double Y, double Width, double Height, double R, ref TExecuteContext ExecuteContext)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Height` [double](https://learn.microsoft.com/dotnet/api/system.double)

`R` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CADIPC_Model_ICadIpcSketch_AddSlot_System_Double_System_Double_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddSlot\(double, double, double, double, double, ref TExecuteContext\)

```csharp
void AddSlot(double X1, double Y1, double X2, double Y2, double R, ref TExecuteContext ExecuteContext)
```

#### Parameters

`X1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`X2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`R` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CADIPC_Model_ICadIpcSketch_DxfLayerNames_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> DxfLayerNames\(string, ref TExecuteContext\)

```csharp
IListString DxfLayerNames(string FileName, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CADIPC_Model_ICadIpcSketch_GetContour_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetContour\(int, ref TExecuteContext\)

```csharp
ICadIpcSketchContour GetContour(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcSketchContour](CADIPC.Model.ICadIpcSketchContour.md)

### <a id="CADIPC_Model_ICadIpcSketch_GetContourCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetContourCount\(ref TExecuteContext\)

```csharp
int GetContourCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADIPC_Model_ICadIpcSketch_GetFace_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFace\(int, ref TExecuteContext\)

```csharp
ICadIpcSketchFace GetFace(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcSketchFace](CADIPC.Model.ICadIpcSketchFace.md)

### <a id="CADIPC_Model_ICadIpcSketch_GetFaceCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFaceCount\(ref TExecuteContext\)

```csharp
int GetFaceCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADIPC_Model_ICadIpcSketch_GetFeature_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFeature\(ref TExecuteContext\)

```csharp
ICadIpcFeature GetFeature(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcFeature](CADIPC.Feature.ICadIpcFeature.md)

### <a id="CADIPC_Model_ICadIpcSketch_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADIPC_Model_ICadIpcSketch_GetSegment_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSegment\(int, ref TExecuteContext\)

```csharp
ICadIpcSegment GetSegment(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICadIpcSegment](CADIPC.Model.ICadIpcSegment.md)

### <a id="CADIPC_Model_ICadIpcSketch_GetSegmentCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSegmentCount\(ref TExecuteContext\)

```csharp
int GetSegmentCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CADIPC_Model_ICadIpcSketch_Load_System_String_CAMAPI_Generic_List_IListString_CAMIPC_ExecuteContext_TExecuteContext__"></a> Load\(string, IListString, ref TExecuteContext\)

```csharp
void Load(string FileName, IListString Layers, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Layers` [IListString](CAMAPI.Generic.List.IListString.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

