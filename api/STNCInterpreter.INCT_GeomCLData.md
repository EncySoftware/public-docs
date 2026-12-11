# <a id="STNCInterpreter_INCT_GeomCLData"></a> Interface INCT\_GeomCLData

Namespace: [STNCInterpreter](STNCInterpreter.md)  
Assembly: STNCInterpreter.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("86013BD3-829B-474D-ACF5-DA3FFEC77302")]
public interface INCT_GeomCLData
```

## Methods

### <a id="STNCInterpreter_INCT_GeomCLData_AddCoolant_System_Boolean_System_Int32_"></a> AddCoolant\(bool, int\)

```csharp
void AddCoolant(bool OnOff, int PipeNumber)
```

#### Parameters

`OnOff` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`PipeNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_GeomCLData_AddDelay_System_Double_"></a> AddDelay\(double\)

```csharp
void AddDelay(double Value)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCInterpreter_INCT_GeomCLData_AddLengthCompensation_STNCInterpreter_TNCLengthCompensationMode_System_Int32_"></a> AddLengthCompensation\(TNCLengthCompensationMode, int\)

```csharp
void AddLengthCompensation(TNCLengthCompensationMode Mode, int OffsetNumber)
```

#### Parameters

`Mode` [TNCLengthCompensationMode](STNCInterpreter.TNCLengthCompensationMode.md)

`OffsetNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_GeomCLData_AddLengthCompensationValue_STNCInterpreter_TNCLengthCompensationMode_System_Int32_System_Double_"></a> AddLengthCompensationValue\(TNCLengthCompensationMode, int, double\)

```csharp
void AddLengthCompensationValue(TNCLengthCompensationMode Mode, int OffsetNumber, double Value)
```

#### Parameters

`Mode` [TNCLengthCompensationMode](STNCInterpreter.TNCLengthCompensationMode.md)

`OffsetNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCInterpreter_INCT_GeomCLData_AddLengthCompensationWithSpecifiedAxis_STNCInterpreter_TNCLengthCompensationMode_System_Int32_System_Int32_"></a> AddLengthCompensationWithSpecifiedAxis\(TNCLengthCompensationMode, int, int\)

```csharp
void AddLengthCompensationWithSpecifiedAxis(TNCLengthCompensationMode Mode, int SpecifiedAxis, int OffsetNumber)
```

#### Parameters

`Mode` [TNCLengthCompensationMode](STNCInterpreter.TNCLengthCompensationMode.md)

`SpecifiedAxis` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`OffsetNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_GeomCLData_AddOpStop"></a> AddOpStop\(\)

```csharp
void AddOpStop()
```

### <a id="STNCInterpreter_INCT_GeomCLData_AddRadiusCompensation_STNCInterpreter_TNCRadiusCompensationMode_System_Int32_"></a> AddRadiusCompensation\(TNCRadiusCompensationMode, int\)

```csharp
void AddRadiusCompensation(TNCRadiusCompensationMode Mode, int OffsetNumber)
```

#### Parameters

`Mode` [TNCRadiusCompensationMode](STNCInterpreter.TNCRadiusCompensationMode.md)

`OffsetNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_GeomCLData_AddRadiusCompensationValue_STNCInterpreter_TNCRadiusCompensationMode_System_Int32_System_Double_System_Double_"></a> AddRadiusCompensationValue\(TNCRadiusCompensationMode, int, double, double\)

```csharp
void AddRadiusCompensationValue(TNCRadiusCompensationMode Mode, int OffsetNumber, double Value, double Value2)
```

#### Parameters

`Mode` [TNCRadiusCompensationMode](STNCInterpreter.TNCRadiusCompensationMode.md)

`OffsetNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Value2` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCInterpreter_INCT_GeomCLData_AddSpindleOff"></a> AddSpindleOff\(\)

```csharp
void AddSpindleOff()
```

### <a id="STNCInterpreter_INCT_GeomCLData_AddSpindleOrient_System_Double_"></a> AddSpindleOrient\(double\)

```csharp
void AddSpindleOrient(double OrientationAngle)
```

#### Parameters

`OrientationAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCInterpreter_INCT_GeomCLData_AddSpindleSpeedOnCSS_System_Double_System_Double_System_Int32_System_Boolean_"></a> AddSpindleSpeedOnCSS\(double, double, int, bool\)

```csharp
void AddSpindleSpeedOnCSS(double CSS, double MaxRPM, int Range, bool Direction)
```

#### Parameters

`CSS` [double](https://learn.microsoft.com/dotnet/api/system.double)

`MaxRPM` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Range` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Direction` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_GeomCLData_AddSpindleSpeedOnRPM_System_Double_System_Int32_System_Boolean_"></a> AddSpindleSpeedOnRPM\(double, int, bool\)

```csharp
void AddSpindleSpeedOnRPM(double RPM, int Range, bool Direction)
```

#### Parameters

`RPM` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Range` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Direction` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_GeomCLData_ArcTo2d_STNCInterpreter_TNC3DPoint_STNCInterpreter_TNC3DPoint_STNCInterpreter_TNCPlaneType_System_Double_System_Boolean_"></a> ArcTo2d\(TNC3DPoint, TNC3DPoint, TNCPlaneType, double, bool\)

```csharp
void ArcTo2d(TNC3DPoint Pe, TNC3DPoint Pc, TNCPlaneType Plane, double R, bool CanBeFull)
```

#### Parameters

`Pe` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`Pc` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`Plane` [TNCPlaneType](STNCInterpreter.TNCPlaneType.md)

`R` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CanBeFull` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_GeomCLData_ArcTo3d_STNCInterpreter_TNC3DPoint_STNCInterpreter_TNC3DPoint_STNCInterpreter_TNC3DPoint_System_Double_System_Boolean_"></a> ArcTo3d\(TNC3DPoint, TNC3DPoint, TNC3DPoint, double, bool\)

```csharp
void ArcTo3d(TNC3DPoint Pe, TNC3DPoint Pc, TNC3DPoint Nc, double R, bool CanBeFull)
```

#### Parameters

`Pe` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`Pc` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`Nc` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`R` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CanBeFull` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_GeomCLData_ArcTo5d_STNCInterpreter_TNC3DPoint_STNCInterpreter_TNC3DPoint_STNCInterpreter_TNC3DPoint_STNCInterpreter_TNC3DPoint_System_Double_System_Boolean_"></a> ArcTo5d\(TNC3DPoint, TNC3DPoint, TNC3DPoint, TNC3DPoint, double, bool\)

```csharp
void ArcTo5d(TNC3DPoint Pe, TNC3DPoint Ne, TNC3DPoint Pc, TNC3DPoint Nc, double R, bool CanBeFull)
```

#### Parameters

`Pe` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`Ne` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`Pc` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`Nc` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`R` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CanBeFull` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_GeomCLData_ArcTo6d_STNCInterpreter_TNC3DMatrix_STNCInterpreter_TNC3DPoint_STNCInterpreter_TNC3DPoint_System_Double_System_Boolean_"></a> ArcTo6d\(TNC3DMatrix, TNC3DPoint, TNC3DPoint, double, bool\)

```csharp
void ArcTo6d(TNC3DMatrix Pe, TNC3DPoint Pc, TNC3DPoint Nc, double R, bool CanBeFull)
```

#### Parameters

`Pe` [TNC3DMatrix](STNCInterpreter.TNC3DMatrix.md)

`Pc` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`Nc` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`R` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CanBeFull` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_GeomCLData_CreateCircularMotionFormer"></a> CreateCircularMotionFormer\(\)

```csharp
object CreateCircularMotionFormer()
```

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="STNCInterpreter_INCT_GeomCLData_CreateDrillingCycleFormer_STNCInterpreter_TNCDrillingCycleType_"></a> CreateDrillingCycleFormer\(TNCDrillingCycleType\)

```csharp
object CreateDrillingCycleFormer(TNCDrillingCycleType CycleType)
```

#### Parameters

`CycleType` [TNCDrillingCycleType](STNCInterpreter.TNCDrillingCycleType.md)

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="STNCInterpreter_INCT_GeomCLData_CreateLatheCycleFormer_STNCInterpreter_TNCLatheCycleType_"></a> CreateLatheCycleFormer\(TNCLatheCycleType\)

```csharp
object CreateLatheCycleFormer(TNCLatheCycleType CycleType)
```

#### Parameters

`CycleType` [TNCLatheCycleType](STNCInterpreter.TNCLatheCycleType.md)

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="STNCInterpreter_INCT_GeomCLData_CreateLinearMotionFormer"></a> CreateLinearMotionFormer\(\)

```csharp
object CreateLinearMotionFormer()
```

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="STNCInterpreter_INCT_GeomCLData_CutTo3d_STNCInterpreter_TNC3DPoint_"></a> CutTo3d\(TNC3DPoint\)

```csharp
void CutTo3d(TNC3DPoint P)
```

#### Parameters

`P` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

### <a id="STNCInterpreter_INCT_GeomCLData_CutTo5d_STNCInterpreter_TNC3DPoint_STNCInterpreter_TNC3DPoint_"></a> CutTo5d\(TNC3DPoint, TNC3DPoint\)

```csharp
void CutTo5d(TNC3DPoint P, TNC3DPoint N)
```

#### Parameters

`P` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`N` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

### <a id="STNCInterpreter_INCT_GeomCLData_CutTo6d_STNCInterpreter_TNC3DMatrix_"></a> CutTo6d\(TNC3DMatrix\)

```csharp
void CutTo6d(TNC3DMatrix P)
```

#### Parameters

`P` [TNC3DMatrix](STNCInterpreter.TNC3DMatrix.md)

### <a id="STNCInterpreter_INCT_GeomCLData_GetFeedrateUnits"></a> GetFeedrateUnits\(\)

```csharp
TNCFeedrateMeasure GetFeedrateUnits()
```

#### Returns

 [TNCFeedrateMeasure](STNCInterpreter.TNCFeedrateMeasure.md)

### <a id="STNCInterpreter_INCT_GeomCLData_GetLastPosition_STNCInterpreter_TNC3DPoint__STNCInterpreter_TNC3DPoint__"></a> GetLastPosition\(out TNC3DPoint, out TNC3DPoint\)

```csharp
void GetLastPosition(out TNC3DPoint P, out TNC3DPoint N)
```

#### Parameters

`P` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`N` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

### <a id="STNCInterpreter_INCT_GeomCLData_GetSystemUnits"></a> GetSystemUnits\(\)

```csharp
TNCSystemMeasure GetSystemUnits()
```

#### Returns

 [TNCSystemMeasure](STNCInterpreter.TNCSystemMeasure.md)

### <a id="STNCInterpreter_INCT_GeomCLData_OutFeed_STNCInterpreter_TNCFeedType_System_Double_System_Boolean_"></a> OutFeed\(TNCFeedType, double, bool\)

```csharp
void OutFeed(TNCFeedType Feed, double Value, bool mpm)
```

#### Parameters

`Feed` [TNCFeedType](STNCInterpreter.TNCFeedType.md)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`mpm` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_GeomCLData_OutStandardFeed_STNCInterpreter_TNCFeedType_"></a> OutStandardFeed\(TNCFeedType\)

```csharp
void OutStandardFeed(TNCFeedType Feed)
```

#### Parameters

`Feed` [TNCFeedType](STNCInterpreter.TNCFeedType.md)

### <a id="STNCInterpreter_INCT_GeomCLData_SetCurrentPlane_STNCInterpreter_TNCPlaneType_"></a> SetCurrentPlane\(TNCPlaneType\)

```csharp
void SetCurrentPlane(TNCPlaneType Plane)
```

#### Parameters

`Plane` [TNCPlaneType](STNCInterpreter.TNCPlaneType.md)

### <a id="STNCInterpreter_INCT_GeomCLData_SetFeedrateUnits_STNCInterpreter_TNCFeedrateMeasure_"></a> SetFeedrateUnits\(TNCFeedrateMeasure\)

```csharp
void SetFeedrateUnits(TNCFeedrateMeasure Units)
```

#### Parameters

`Units` [TNCFeedrateMeasure](STNCInterpreter.TNCFeedrateMeasure.md)

### <a id="STNCInterpreter_INCT_GeomCLData_SetSystemUnits_STNCInterpreter_TNCSystemMeasure_"></a> SetSystemUnits\(TNCSystemMeasure\)

```csharp
void SetSystemUnits(TNCSystemMeasure Units)
```

#### Parameters

`Units` [TNCSystemMeasure](STNCInterpreter.TNCSystemMeasure.md)

### <a id="STNCInterpreter_INCT_GeomCLData_WasMovement"></a> WasMovement\(\)

```csharp
bool WasMovement()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

