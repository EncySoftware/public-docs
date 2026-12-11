# <a id="CADAPI_Model_ICadApiSketchFace"></a> Interface ICadApiSketchFace

Namespace: [CADAPI.Model](CADAPI.Model.md)  
Assembly: CADAPI.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("1BDCCEFD-394A-4AF4-9752-3F410695A9B5")]
public interface ICadApiSketchFace
```

## Properties

### <a id="CADAPI_Model_ICadApiSketchFace_Area"></a> Area

```csharp
double Area { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_Model_ICadApiSketchFace_BaseZ"></a> BaseZ

```csharp
double BaseZ { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_Model_ICadApiSketchFace_SegmentCount"></a> SegmentCount

```csharp
int SegmentCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CADAPI_Model_ICadApiSketchFace_Segment_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> Segment\(int, out TResultStatus\)

```csharp
ICadApiSegment Segment(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiSegment](CADAPI.Model.ICadApiSegment.md)

