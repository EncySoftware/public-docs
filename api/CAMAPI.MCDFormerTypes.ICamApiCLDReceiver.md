# <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver"></a> Interface ICamApiCLDReceiver

Namespace: [CAMAPI.MCDFormerTypes](CAMAPI.MCDFormerTypes.md)  
Assembly: CAMAPI.MCDFormerTypes.dll  

```csharp
[Guid("D947E098-92B6-4BAC-9CA5-E3914CBF7904")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiCLDReceiver
```

## Methods

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_AddComment_System_String_"></a> AddComment\(string\)

```csharp
void AddComment(string Comment)
```

#### Parameters

`Comment` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_AddCoolant_System_Boolean_System_Int32_"></a> AddCoolant\(bool, int\)

```csharp
void AddCoolant(bool OnOff, int PipeNumber)
```

#### Parameters

`OnOff` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`PipeNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_AddDelay_System_Double_"></a> AddDelay\(double\)

```csharp
void AddDelay(double Value)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_AddExtCyclePropBol_System_Int32_System_Boolean_"></a> AddExtCyclePropBol\(int, bool\)

```csharp
void AddExtCyclePropBol(int PropCode, bool PropValue)
```

#### Parameters

`PropCode` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`PropValue` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_AddExtCyclePropFlt_System_Int32_System_Double_"></a> AddExtCyclePropFlt\(int, double\)

```csharp
void AddExtCyclePropFlt(int PropCode, double PropValue)
```

#### Parameters

`PropCode` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`PropValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_AddExtCyclePropInt_System_Int32_System_Int32_"></a> AddExtCyclePropInt\(int, int\)

```csharp
void AddExtCyclePropInt(int PropCode, int PropValue)
```

#### Parameters

`PropCode` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`PropValue` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_AddExtCyclePropStr_System_Int32_System_String_"></a> AddExtCyclePropStr\(int, string\)

```csharp
void AddExtCyclePropStr(int PropCode, string PropValue)
```

#### Parameters

`PropCode` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`PropValue` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_AddInsert_System_String_"></a> AddInsert\(string\)

```csharp
void AddInsert(string InsString)
```

#### Parameters

`InsString` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_AddLengthCompensation_CAMAPI_MCDFormerTypes_TLengthCompensationMode_System_Int32_"></a> AddLengthCompensation\(TLengthCompensationMode, int\)

```csharp
void AddLengthCompensation(TLengthCompensationMode mode, int CorrNumber)
```

#### Parameters

`mode` [TLengthCompensationMode](CAMAPI.MCDFormerTypes.TLengthCompensationMode.md)

`CorrNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_AddOpStop"></a> AddOpStop\(\)

```csharp
void AddOpStop()
```

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_AddPrint_System_String_"></a> AddPrint\(string\)

```csharp
void AddPrint(string Text)
```

#### Parameters

`Text` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_AddRadiusCompensation_CAMAPI_MCDFormerTypes_TRadiusCompensationMode_System_Int32_"></a> AddRadiusCompensation\(TRadiusCompensationMode, int\)

```csharp
void AddRadiusCompensation(TRadiusCompensationMode mode, int CorrNumber)
```

#### Parameters

`mode` [TRadiusCompensationMode](CAMAPI.MCDFormerTypes.TRadiusCompensationMode.md)

`CorrNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_AddSpindleOff"></a> AddSpindleOff\(\)

```csharp
void AddSpindleOff()
```

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_AddSpindleOrient_System_Double_"></a> AddSpindleOrient\(double\)

```csharp
void AddSpindleOrient(double OrientationAngle)
```

#### Parameters

`OrientationAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_AddSpindleSpeedOnCSS_System_Double_System_Double_System_Int32_System_Boolean_"></a> AddSpindleSpeedOnCSS\(double, double, int, bool\)

```csharp
void AddSpindleSpeedOnCSS(double CSS, double MaxRPM, int Range, bool Direction)
```

#### Parameters

`CSS` [double](https://learn.microsoft.com/dotnet/api/system.double)

`MaxRPM` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Range` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Direction` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_AddSpindleSpeedOnRPM_System_Double_System_Int32_System_Boolean_"></a> AddSpindleSpeedOnRPM\(double, int, bool\)

```csharp
void AddSpindleSpeedOnRPM(double RPM, int Range, bool Direction)
```

#### Parameters

`RPM` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Range` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Direction` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_ArcTo2d_STTypes_TST3DPoint_STTypes_TST3DPoint_CAMAPI_MCDFormerTypes_TCLDPlaneType_System_Double_System_Boolean_"></a> ArcTo2d\(TST3DPoint, TST3DPoint, TCLDPlaneType, double, bool\)

```csharp
void ArcTo2d(TST3DPoint pe, TST3DPoint pc, TCLDPlaneType Plane, double Rc, bool CanBeFull)
```

#### Parameters

`pe` [TST3DPoint](STTypes.TST3DPoint.md)

`pc` [TST3DPoint](STTypes.TST3DPoint.md)

`Plane` [TCLDPlaneType](CAMAPI.MCDFormerTypes.TCLDPlaneType.md)

`Rc` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CanBeFull` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_ArcTo3d_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_System_Double_System_Boolean_"></a> ArcTo3d\(TST3DPoint, TST3DPoint, TST3DPoint, double, bool\)

```csharp
void ArcTo3d(TST3DPoint pe, TST3DPoint pc, TST3DPoint nc, double Rc, bool CanBeFull)
```

#### Parameters

`pe` [TST3DPoint](STTypes.TST3DPoint.md)

`pc` [TST3DPoint](STTypes.TST3DPoint.md)

`nc` [TST3DPoint](STTypes.TST3DPoint.md)

`Rc` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CanBeFull` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_ArcTo5d_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_System_Double_System_Boolean_"></a> ArcTo5d\(TST3DPoint, TST3DPoint, TST3DPoint, TST3DPoint, double, bool\)

```csharp
void ArcTo5d(TST3DPoint pe, TST3DPoint ne, TST3DPoint pc, TST3DPoint nc, double Rc, bool CanBeFull)
```

#### Parameters

`pe` [TST3DPoint](STTypes.TST3DPoint.md)

`ne` [TST3DPoint](STTypes.TST3DPoint.md)

`pc` [TST3DPoint](STTypes.TST3DPoint.md)

`nc` [TST3DPoint](STTypes.TST3DPoint.md)

`Rc` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CanBeFull` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_ArcTo6d_STTypes_TST3DMatrix_STTypes_TST3DPoint_STTypes_TST3DPoint_System_Double_System_Boolean_"></a> ArcTo6d\(TST3DMatrix, TST3DPoint, TST3DPoint, double, bool\)

```csharp
void ArcTo6d(TST3DMatrix pe, TST3DPoint pc, TST3DPoint nc, double Rc, bool CanBeFull)
```

#### Parameters

`pe` [TST3DMatrix](STTypes.TST3DMatrix.md)

`pc` [TST3DPoint](STTypes.TST3DPoint.md)

`nc` [TST3DPoint](STTypes.TST3DPoint.md)

`Rc` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CanBeFull` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_BeginExtCycle_System_Int32_System_Int32_System_String_"></a> BeginExtCycle\(int, int, string\)

```csharp
void BeginExtCycle(int SubCommands, int SubType, string Comment)
```

#### Parameters

`SubCommands` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`SubType` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Comment` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_BeginItem_CAMAPI_MCDFormerTypes_TCLDItemType_System_String_System_String_"></a> BeginItem\(TCLDItemType, string, string\)

```csharp
void BeginItem(TCLDItemType ItemType, string id, string ItemCaption)
```

#### Parameters

`ItemType` [TCLDItemType](CAMAPI.MCDFormerTypes.TCLDItemType.md)

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ItemCaption` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_CutTo_STTypes_TST3DPoint_"></a> CutTo\(TST3DPoint\)

```csharp
void CutTo(TST3DPoint p)
```

#### Parameters

`p` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_CutTo5d_STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> CutTo5d\(TST3DPoint, TST3DPoint\)

```csharp
void CutTo5d(TST3DPoint p, TST3DPoint n)
```

#### Parameters

`p` [TST3DPoint](STTypes.TST3DPoint.md)

`n` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_CutTo6d_STTypes_TST3DMatrix_"></a> CutTo6d\(TST3DMatrix\)

```csharp
void CutTo6d(TST3DMatrix p)
```

#### Parameters

`p` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_EndExtCycle"></a> EndExtCycle\(\)

```csharp
void EndExtCycle()
```

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_EndItem"></a> EndItem\(\)

```csharp
void EndItem()
```

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_MultiArcTo6d_STTypes_TST3DMatrix_STTypes_TST3DMatrix_"></a> MultiArcTo6d\(TST3DMatrix, TST3DMatrix\)

```csharp
void MultiArcTo6d(TST3DMatrix pm, TST3DMatrix pe)
```

#### Parameters

`pm` [TST3DMatrix](STTypes.TST3DMatrix.md)

`pe` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_OutEffector_System_Int32_System_Boolean_"></a> OutEffector\(int, bool\)

```csharp
void OutEffector(int EffectorID, bool Value)
```

#### Parameters

`EffectorID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_OutFeed_System_Int32_System_Double_System_Boolean_"></a> OutFeed\(int, double, bool\)

```csharp
void OutFeed(int Feed, double Value, bool mpm)
```

#### Parameters

`Feed` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`mpm` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_OutPercentFeed_System_Int32_System_Double_"></a> OutPercentFeed\(int, double\)

```csharp
void OutPercentFeed(int Feed, double Percent)
```

#### Parameters

`Feed` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Percent` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_OutPower_System_Int32_System_Double_"></a> OutPower\(int, double\)

```csharp
void OutPower(int Power, double Value)
```

#### Parameters

`Power` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_OutStandardFeed_System_Int32_"></a> OutStandardFeed\(int\)

```csharp
void OutStandardFeed(int Feed)
```

#### Parameters

`Feed` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_SetCurrentPlane_CAMAPI_MCDFormerTypes_TCLDPlaneType_"></a> SetCurrentPlane\(TCLDPlaneType\)

```csharp
void SetCurrentPlane(TCLDPlaneType Plane)
```

#### Parameters

`Plane` [TCLDPlaneType](CAMAPI.MCDFormerTypes.TCLDPlaneType.md)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_SetGeomLCS_STTypes_TST3DMatrix_"></a> SetGeomLCS\(TST3DMatrix\)

```csharp
void SetGeomLCS(TST3DMatrix M)
```

#### Parameters

`M` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_SetToolContactData_System_Boolean_STTypes_TST3DPoint_"></a> SetToolContactData\(bool, TST3DPoint\)

```csharp
void SetToolContactData(bool IsExists, TST3DPoint cn)
```

#### Parameters

`IsExists` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`cn` [TST3DPoint](STTypes.TST3DPoint.md)

