# <a id="STNCInterpreter_INCT_CLData2"></a> Interface INCT\_CLData2

Namespace: [STNCInterpreter](STNCInterpreter.md)  
Assembly: STNCInterpreter.dll  

```csharp
[Guid("6435BFFB-D45E-40B5-8F54-447666C63691")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface INCT_CLData2 : INCT_CLData
```

#### Implements

[INCT\_CLData](STNCInterpreter.INCT\_CLData.md)

## Methods

### <a id="STNCInterpreter_INCT_CLData2_AddCircle_STNCInterpreter_TNC3DPoint_STNCInterpreter_TNC3DPoint_System_Double_STNCInterpreter_TNCPlaneType_System_Boolean_"></a> AddCircle\(TNC3DPoint, TNC3DPoint, double, TNCPlaneType, bool\)

```csharp
void AddCircle(TNC3DPoint P, TNC3DPoint Pc, double R, TNCPlaneType Plane, bool CanBeFull)
```

#### Parameters

`P` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`Pc` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`R` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Plane` [TNCPlaneType](STNCInterpreter.TNCPlaneType.md)

`CanBeFull` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_CLData2_AddCoolant_System_Boolean_System_Int32_"></a> AddCoolant\(bool, int\)

```csharp
void AddCoolant(bool OnOff, int PipeNumber)
```

#### Parameters

`OnOff` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`PipeNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_CLData2_AddDelay_System_Double_"></a> AddDelay\(double\)

```csharp
void AddDelay(double Value)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCInterpreter_INCT_CLData2_AddLengthCompensation_STNCInterpreter_TNCLengthCompensationMode_System_Int32_"></a> AddLengthCompensation\(TNCLengthCompensationMode, int\)

```csharp
void AddLengthCompensation(TNCLengthCompensationMode Mode, int OffsetNumber)
```

#### Parameters

`Mode` [TNCLengthCompensationMode](STNCInterpreter.TNCLengthCompensationMode.md)

`OffsetNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_CLData2_AddLengthCompensationValue_STNCInterpreter_TNCLengthCompensationMode_System_Int32_System_Double_"></a> AddLengthCompensationValue\(TNCLengthCompensationMode, int, double\)

```csharp
void AddLengthCompensationValue(TNCLengthCompensationMode Mode, int OffsetNumber, double Value)
```

#### Parameters

`Mode` [TNCLengthCompensationMode](STNCInterpreter.TNCLengthCompensationMode.md)

`OffsetNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCInterpreter_INCT_CLData2_AddLengthCompensationWithSpecifiedAxis_STNCInterpreter_TNCLengthCompensationMode_System_Int32_System_Int32_"></a> AddLengthCompensationWithSpecifiedAxis\(TNCLengthCompensationMode, int, int\)

```csharp
void AddLengthCompensationWithSpecifiedAxis(TNCLengthCompensationMode Mode, int SpecifiedAxis, int OffsetNumber)
```

#### Parameters

`Mode` [TNCLengthCompensationMode](STNCInterpreter.TNCLengthCompensationMode.md)

`SpecifiedAxis` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`OffsetNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_CLData2_AddMotion_System_Int32_System_Double_"></a> AddMotion\(int, double\)

```csharp
void AddMotion(int AxisIndex, double Value)
```

#### Parameters

`AxisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCInterpreter_INCT_CLData2_AddOpStop"></a> AddOpStop\(\)

```csharp
void AddOpStop()
```

### <a id="STNCInterpreter_INCT_CLData2_AddOrigin_System_Double_"></a> AddOrigin\(double\)

```csharp
void AddOrigin(double WCSNumber)
```

#### Parameters

`WCSNumber` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCInterpreter_INCT_CLData2_AddOriginByShift_STNCInterpreter_TNC3DPoint_"></a> AddOriginByShift\(TNC3DPoint\)

```csharp
void AddOriginByShift(TNC3DPoint Shift)
```

#### Parameters

`Shift` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

### <a id="STNCInterpreter_INCT_CLData2_AddOriginByShiftAndRotate_STNCInterpreter_TNC3DPoint_System_Double_System_Double_System_Double_STNCInterpreter_TNCEulerAnglesConvention_System_Boolean_System_Boolean_"></a> AddOriginByShiftAndRotate\(TNC3DPoint, double, double, double, TNCEulerAnglesConvention, bool, bool\)

```csharp
void AddOriginByShiftAndRotate(TNC3DPoint Shift, double Ang1, double Ang2, double Ang3, TNCEulerAnglesConvention Convention, bool RotationsAroundMovableAxes, bool AnglesInDegrees)
```

#### Parameters

`Shift` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`Ang1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Ang2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Ang3` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Convention` [TNCEulerAnglesConvention](STNCInterpreter.TNCEulerAnglesConvention.md)

`RotationsAroundMovableAxes` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`AnglesInDegrees` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_CLData2_AddRadiusCompensation_STNCInterpreter_TNCRadiusCompensationMode_System_Int32_"></a> AddRadiusCompensation\(TNCRadiusCompensationMode, int\)

```csharp
void AddRadiusCompensation(TNCRadiusCompensationMode Mode, int OffsetNumber)
```

#### Parameters

`Mode` [TNCRadiusCompensationMode](STNCInterpreter.TNCRadiusCompensationMode.md)

`OffsetNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_CLData2_AddRadiusCompensationValue_STNCInterpreter_TNCRadiusCompensationMode_System_Int32_System_Double_System_Double_"></a> AddRadiusCompensationValue\(TNCRadiusCompensationMode, int, double, double\)

```csharp
void AddRadiusCompensationValue(TNCRadiusCompensationMode Mode, int OffsetNumber, double Value, double Value2)
```

#### Parameters

`Mode` [TNCRadiusCompensationMode](STNCInterpreter.TNCRadiusCompensationMode.md)

`OffsetNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Value2` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCInterpreter_INCT_CLData2_AddSinglePassThread_STNCInterpreter_TNCThreadOrientation_STNCInterpreter_TNCThreadLeadType_System_Double_System_Double_"></a> AddSinglePassThread\(TNCThreadOrientation, TNCThreadLeadType, double, double\)

```csharp
void AddSinglePassThread(TNCThreadOrientation Orient, TNCThreadLeadType LeadType, double Step, double StartAngle)
```

#### Parameters

`Orient` [TNCThreadOrientation](STNCInterpreter.TNCThreadOrientation.md)

`LeadType` [TNCThreadLeadType](STNCInterpreter.TNCThreadLeadType.md)

`Step` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCInterpreter_INCT_CLData2_AddSpindleOff"></a> AddSpindleOff\(\)

```csharp
void AddSpindleOff()
```

### <a id="STNCInterpreter_INCT_CLData2_AddSpindleOrient_System_Double_"></a> AddSpindleOrient\(double\)

```csharp
void AddSpindleOrient(double OrientationAngle)
```

#### Parameters

`OrientationAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCInterpreter_INCT_CLData2_AddSpindleSpeedOnCSS_System_Double_System_Double_System_Int32_System_Boolean_"></a> AddSpindleSpeedOnCSS\(double, double, int, bool\)

```csharp
void AddSpindleSpeedOnCSS(double CSS, double MaxRPM, int Range, bool Direction)
```

#### Parameters

`CSS` [double](https://learn.microsoft.com/dotnet/api/system.double)

`MaxRPM` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Range` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Direction` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_CLData2_AddSpindleSpeedOnRPM_System_Double_System_Int32_System_Boolean_"></a> AddSpindleSpeedOnRPM\(double, int, bool\)

```csharp
void AddSpindleSpeedOnRPM(double RPM, int Range, bool Direction)
```

#### Parameters

`RPM` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Range` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Direction` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_CLData2_AddStop"></a> AddStop\(\)

```csharp
void AddStop()
```

### <a id="STNCInterpreter_INCT_CLData2_AddTooltipMotion_System_Int32_System_Double_"></a> AddTooltipMotion\(int, double\)

```csharp
void AddTooltipMotion(int AxisIndex, double Value)
```

#### Parameters

`AxisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCInterpreter_INCT_CLData2_CloseMultiMotion"></a> CloseMultiMotion\(\)

```csharp
void CloseMultiMotion()
```

### <a id="STNCInterpreter_INCT_CLData2_CloseTooltipMotion"></a> CloseTooltipMotion\(\)

```csharp
void CloseTooltipMotion()
```

### <a id="STNCInterpreter_INCT_CLData2_CreateCircularMotionFormer"></a> CreateCircularMotionFormer\(\)

```csharp
object CreateCircularMotionFormer()
```

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="STNCInterpreter_INCT_CLData2_CreateDrillingCycleFormer_STNCInterpreter_TNCDrillingCycleType_"></a> CreateDrillingCycleFormer\(TNCDrillingCycleType\)

```csharp
object CreateDrillingCycleFormer(TNCDrillingCycleType CycleType)
```

#### Parameters

`CycleType` [TNCDrillingCycleType](STNCInterpreter.TNCDrillingCycleType.md)

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="STNCInterpreter_INCT_CLData2_CreateLatheCycleFormer_STNCInterpreter_TNCLatheCycleType_"></a> CreateLatheCycleFormer\(TNCLatheCycleType\)

```csharp
object CreateLatheCycleFormer(TNCLatheCycleType CycleType)
```

#### Parameters

`CycleType` [TNCLatheCycleType](STNCInterpreter.TNCLatheCycleType.md)

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="STNCInterpreter_INCT_CLData2_CreateLinearMotionFormer"></a> CreateLinearMotionFormer\(\)

```csharp
object CreateLinearMotionFormer()
```

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="STNCInterpreter_INCT_CLData2_CreateMillingCycleFormer_STNCInterpreter_TNCMillingCycleType_"></a> CreateMillingCycleFormer\(TNCMillingCycleType\)

```csharp
object CreateMillingCycleFormer(TNCMillingCycleType CycleType)
```

#### Parameters

`CycleType` [TNCMillingCycleType](STNCInterpreter.TNCMillingCycleType.md)

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="STNCInterpreter_INCT_CLData2_GetActiveSpindle"></a> GetActiveSpindle\(\)

```csharp
int GetActiveSpindle()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_CLData2_GetAxisValue_System_Int32_"></a> GetAxisValue\(int\)

```csharp
double GetAxisValue(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCInterpreter_INCT_CLData2_GetFeedrateUnits"></a> GetFeedrateUnits\(\)

```csharp
TNCFeedrateMeasure GetFeedrateUnits()
```

#### Returns

 [TNCFeedrateMeasure](STNCInterpreter.TNCFeedrateMeasure.md)

### <a id="STNCInterpreter_INCT_CLData2_GetSystemUnits"></a> GetSystemUnits\(\)

```csharp
TNCSystemMeasure GetSystemUnits()
```

#### Returns

 [TNCSystemMeasure](STNCInterpreter.TNCSystemMeasure.md)

### <a id="STNCInterpreter_INCT_CLData2_LoadTool_System_Int32_"></a> LoadTool\(int\)

```csharp
void LoadTool(int ToolID)
```

#### Parameters

`ToolID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_CLData2_OpenMultiMotion_STNCInterpreter_TNCGotoMode_"></a> OpenMultiMotion\(TNCGotoMode\)

```csharp
void OpenMultiMotion(TNCGotoMode GotoMode)
```

#### Parameters

`GotoMode` [TNCGotoMode](STNCInterpreter.TNCGotoMode.md)

### <a id="STNCInterpreter_INCT_CLData2_OpenTooltipMotion_STNCInterpreter_TNCTooltipMode_"></a> OpenTooltipMotion\(TNCTooltipMode\)

```csharp
void OpenTooltipMotion(TNCTooltipMode Mode)
```

#### Parameters

`Mode` [TNCTooltipMode](STNCInterpreter.TNCTooltipMode.md)

### <a id="STNCInterpreter_INCT_CLData2_OutCylindricalInterpolation_System_Boolean_System_Double_"></a> OutCylindricalInterpolation\(bool, double\)

```csharp
void OutCylindricalInterpolation(bool Enable, double Radius)
```

#### Parameters

`Enable` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCInterpreter_INCT_CLData2_OutFeed_STNCInterpreter_TNCFeedType_System_Double_System_Boolean_"></a> OutFeed\(TNCFeedType, double, bool\)

```csharp
void OutFeed(TNCFeedType Feed, double Value, bool mpm)
```

#### Parameters

`Feed` [TNCFeedType](STNCInterpreter.TNCFeedType.md)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`mpm` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_CLData2_OutPolarInterpolation_System_Boolean_"></a> OutPolarInterpolation\(bool\)

```csharp
void OutPolarInterpolation(bool Enable)
```

#### Parameters

`Enable` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_CLData2_OutStandardFeed_STNCInterpreter_TNCFeedType_"></a> OutStandardFeed\(TNCFeedType\)

```csharp
void OutStandardFeed(TNCFeedType Feed)
```

#### Parameters

`Feed` [TNCFeedType](STNCInterpreter.TNCFeedType.md)

### <a id="STNCInterpreter_INCT_CLData2_ResetOrigin"></a> ResetOrigin\(\)

```csharp
void ResetOrigin()
```

### <a id="STNCInterpreter_INCT_CLData2_SetActiveSpindle_System_Int32_"></a> SetActiveSpindle\(int\)

```csharp
void SetActiveSpindle(int Number)
```

#### Parameters

`Number` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_CLData2_SetCurrentPlane_STNCInterpreter_TNCPlaneType_"></a> SetCurrentPlane\(TNCPlaneType\)

```csharp
void SetCurrentPlane(TNCPlaneType Plane)
```

#### Parameters

`Plane` [TNCPlaneType](STNCInterpreter.TNCPlaneType.md)

### <a id="STNCInterpreter_INCT_CLData2_SetFeedrateUnits_STNCInterpreter_TNCFeedrateMeasure_"></a> SetFeedrateUnits\(TNCFeedrateMeasure\)

```csharp
void SetFeedrateUnits(TNCFeedrateMeasure Units)
```

#### Parameters

`Units` [TNCFeedrateMeasure](STNCInterpreter.TNCFeedrateMeasure.md)

### <a id="STNCInterpreter_INCT_CLData2_SetRTCPMode_System_Boolean_"></a> SetRTCPMode\(bool\)

```csharp
void SetRTCPMode(bool Enable)
```

#### Parameters

`Enable` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_CLData2_SetSystemUnits_STNCInterpreter_TNCSystemMeasure_"></a> SetSystemUnits\(TNCSystemMeasure\)

```csharp
void SetSystemUnits(TNCSystemMeasure Units)
```

#### Parameters

`Units` [TNCSystemMeasure](STNCInterpreter.TNCSystemMeasure.md)

### <a id="STNCInterpreter_INCT_CLData2_SetTooltipAttitude_System_Double_System_Double_System_Double_STNCInterpreter_TNCEulerAnglesConvention_System_Boolean_System_Boolean_"></a> SetTooltipAttitude\(double, double, double, TNCEulerAnglesConvention, bool, bool\)

```csharp
void SetTooltipAttitude(double Ang1, double Ang2, double Ang3, TNCEulerAnglesConvention Convention, bool RotationsAroundMovableAxes, bool AnglesInDegrees)
```

#### Parameters

`Ang1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Ang2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Ang3` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Convention` [TNCEulerAnglesConvention](STNCInterpreter.TNCEulerAnglesConvention.md)

`RotationsAroundMovableAxes` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`AnglesInDegrees` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_CLData2_SetTooltipAttitude2_System_Double_System_Double_System_Double_System_Double_"></a> SetTooltipAttitude2\(double, double, double, double\)

```csharp
void SetTooltipAttitude2(double qx, double qy, double qz, double qw)
```

#### Parameters

`qx` [double](https://learn.microsoft.com/dotnet/api/system.double)

`qy` [double](https://learn.microsoft.com/dotnet/api/system.double)

`qz` [double](https://learn.microsoft.com/dotnet/api/system.double)

`qw` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCInterpreter_INCT_CLData2_SetTooltipFlip_STNCInterpreter_TNCFlipType_System_Boolean_"></a> SetTooltipFlip\(TNCFlipType, bool\)

```csharp
void SetTooltipFlip(TNCFlipType FlipType, bool Value)
```

#### Parameters

`FlipType` [TNCFlipType](STNCInterpreter.TNCFlipType.md)

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_CLData2_SetTooltipPosition_STNCInterpreter_TNC3DPoint_"></a> SetTooltipPosition\(TNC3DPoint\)

```csharp
void SetTooltipPosition(TNC3DPoint P)
```

#### Parameters

`P` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

### <a id="STNCInterpreter_INCT_CLData2_WasAxisMovement_System_Int32_"></a> WasAxisMovement\(int\)

```csharp
bool WasAxisMovement(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

