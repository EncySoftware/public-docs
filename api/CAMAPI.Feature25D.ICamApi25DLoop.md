# <a id="CAMAPI_Feature25D_ICamApi25DLoop"></a> Interface ICamApi25DLoop

Namespace: [CAMAPI.Feature25D](CAMAPI.Feature25D.md)  
Assembly: CAMAPI.Feature25D.dll  

```csharp
[Guid("3F86F246-7ECA-49E5-9465-C0923089CB11")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApi25DLoop
```

## Properties

### <a id="CAMAPI_Feature25D_ICamApi25DLoop_CircleDiameter"></a> CircleDiameter

```csharp
double CircleDiameter { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_Feature25D_ICamApi25DLoop_SegmentBottomEdgeSize_System_Int32_"></a> SegmentBottomEdgeSize\[int\]

```csharp
double SegmentBottomEdgeSize[int Index] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_Feature25D_ICamApi25DLoop_SegmentBottomEdgeTreatment_System_Int32_"></a> SegmentBottomEdgeTreatment\[int\]

```csharp
TCamApi25DEdgeTreatment SegmentBottomEdgeTreatment[int Index] { get; }
```

#### Property Value

 [TCamApi25DEdgeTreatment](CAMAPI.Feature25D.TCamApi25DEdgeTreatment.md)

### <a id="CAMAPI_Feature25D_ICamApi25DLoop_SegmentCount"></a> SegmentCount

```csharp
int SegmentCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Feature25D_ICamApi25DLoop_SegmentDraftAngle_System_Int32_"></a> SegmentDraftAngle\[int\]

```csharp
double SegmentDraftAngle[int Index] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_Feature25D_ICamApi25DLoop_SegmentEndParameter_System_Int32_"></a> SegmentEndParameter\[int\]

```csharp
double SegmentEndParameter[int Index] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_Feature25D_ICamApi25DLoop_SegmentIsOpen_System_Int32_"></a> SegmentIsOpen\[int\]

```csharp
bool SegmentIsOpen[int Index] { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Feature25D_ICamApi25DLoop_SegmentStartParameter_System_Int32_"></a> SegmentStartParameter\[int\]

```csharp
double SegmentStartParameter[int Index] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_Feature25D_ICamApi25DLoop_SegmentTopEdgeSize_System_Int32_"></a> SegmentTopEdgeSize\[int\]

```csharp
double SegmentTopEdgeSize[int Index] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_Feature25D_ICamApi25DLoop_SegmentTopEdgeTreatment_System_Int32_"></a> SegmentTopEdgeTreatment\[int\]

```csharp
TCamApi25DEdgeTreatment SegmentTopEdgeTreatment[int Index] { get; }
```

#### Property Value

 [TCamApi25DEdgeTreatment](CAMAPI.Feature25D.TCamApi25DEdgeTreatment.md)

## Methods

### <a id="CAMAPI_Feature25D_ICamApi25DLoop_GetCurve"></a> GetCurve\(\)

```csharp
ICamApiCurve GetCurve()
```

#### Returns

 [ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)

