# <a id="CAMAPI_Feature25D_ICamApi25DFeature"></a> Interface ICamApi25DFeature

Namespace: [CAMAPI.Feature25D](CAMAPI.Feature25D.md)  
Assembly: CAMAPI.Feature25D.dll  

```csharp
[Guid("197A4D38-315E-4119-A28F-69FF8718B834")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApi25DFeature
```

## Properties

### <a id="CAMAPI_Feature25D_ICamApi25DFeature_Assumption_System_Int32_"></a> Assumption\[int\]

```csharp
string Assumption[int Index] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Feature25D_ICamApi25DFeature_AssumptionCount"></a> AssumptionCount

```csharp
int AssumptionCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Feature25D_ICamApi25DFeature_Callout"></a> Callout

```csharp
ICamApiPmiCallout Callout { get; }
```

#### Property Value

 [ICamApiPmiCallout](CAMAPI.Pmi.ICamApiPmiCallout.md)

### <a id="CAMAPI_Feature25D_ICamApi25DFeature_DrawingFeatureId"></a> DrawingFeatureId

```csharp
int DrawingFeatureId { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Feature25D_ICamApi25DFeature_DrawingNode"></a> DrawingNode

```csharp
string DrawingNode { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Feature25D_ICamApi25DFeature_IsAmbiguous"></a> IsAmbiguous

```csharp
bool IsAmbiguous { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Feature25D_ICamApi25DFeature_IsIncomplete"></a> IsIncomplete

```csharp
bool IsIncomplete { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Feature25D_ICamApi25DFeature_Level_System_Int32_"></a> Level\[int\]

```csharp
ICamApi25DLevel Level[int Index] { get; }
```

#### Property Value

 [ICamApi25DLevel](CAMAPI.Feature25D.ICamApi25DLevel.md)

### <a id="CAMAPI_Feature25D_ICamApi25DFeature_LevelCount"></a> LevelCount

```csharp
int LevelCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Feature25D_ICamApi25DFeature_PlaceCount"></a> PlaceCount

```csharp
int PlaceCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Feature25D_ICamApi25DFeature_PlaceOffsetX_System_Int32_"></a> PlaceOffsetX\[int\]

```csharp
double PlaceOffsetX[int Index] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_Feature25D_ICamApi25DFeature_PlaceOffsetY_System_Int32_"></a> PlaceOffsetY\[int\]

```csharp
double PlaceOffsetY[int Index] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_Feature25D_ICamApi25DFeature_PlaceRotation_System_Int32_"></a> PlaceRotation\[int\]

```csharp
double PlaceRotation[int Index] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_Feature25D_ICamApi25DFeature_PlaneId"></a> PlaneId

```csharp
long PlaneId { get; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_Feature25D_ICamApi25DFeature_Pmi_System_Int32_"></a> Pmi\[int\]

```csharp
ICamApi25DPmiBinding Pmi[int Index] { get; }
```

#### Property Value

 [ICamApi25DPmiBinding](CAMAPI.Feature25D.ICamApi25DPmiBinding.md)

### <a id="CAMAPI_Feature25D_ICamApi25DFeature_PmiCount"></a> PmiCount

```csharp
int PmiCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Feature25D_ICamApi25DFeature_Rectangle"></a> Rectangle

```csharp
ICamApi25DRectangle Rectangle { get; }
```

#### Property Value

 [ICamApi25DRectangle](CAMAPI.Feature25D.ICamApi25DRectangle.md)

### <a id="CAMAPI_Feature25D_ICamApi25DFeature_Shape"></a> Shape

```csharp
TCamApi25DShape Shape { get; }
```

#### Property Value

 [TCamApi25DShape](CAMAPI.Feature25D.TCamApi25DShape.md)

### <a id="CAMAPI_Feature25D_ICamApi25DFeature_Slot"></a> Slot

```csharp
ICamApi25DSlot Slot { get; }
```

#### Property Value

 [ICamApi25DSlot](CAMAPI.Feature25D.ICamApi25DSlot.md)

### <a id="CAMAPI_Feature25D_ICamApi25DFeature_SourceObjectCount"></a> SourceObjectCount

```csharp
int SourceObjectCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Feature25D_ICamApi25DFeature_SourceObjectId_System_Int32_"></a> SourceObjectId\[int\]

```csharp
long SourceObjectId[int Index] { get; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_Feature25D_ICamApi25DFeature_ThreadLength"></a> ThreadLength

```csharp
double ThreadLength { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_Feature25D_ICamApi25DFeature_Turned"></a> Turned

```csharp
ICamApi25DTurned Turned { get; }
```

#### Property Value

 [ICamApi25DTurned](CAMAPI.Feature25D.ICamApi25DTurned.md)

