# <a id="CADAPI_Model_ICadApiSketchContour"></a> Interface ICadApiSketchContour

Namespace: [CADAPI.Model](CADAPI.Model.md)  
Assembly: CADAPI.Model.dll  

```csharp
[Guid("DF5D4B20-3D42-407A-B237-1256C58ECD66")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICadApiSketchContour
```

## Properties

### <a id="CADAPI_Model_ICadApiSketchContour_SegmentCount"></a> SegmentCount

```csharp
int SegmentCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CADAPI_Model_ICadApiSketchContour_Segment_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> Segment\(int, out TResultStatus\)

```csharp
ICadApiSegment Segment(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICadApiSegment](CADAPI.Model.ICadApiSegment.md)

