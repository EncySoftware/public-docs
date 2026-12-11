# <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault"></a> Class CLDRecevierWrapperDefault

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Simple wrapper over [ICamApiCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiCLDReceiver.md) interface, so it can be parent to other classes,
which override only some methods

```csharp
public class CLDRecevierWrapperDefault : ICamApiCLDReceiver, IDisposable
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CLDRecevierWrapperDefault](CAMAPI.DotnetHelper.CLDRecevierWrapperDefault.md)

#### Implements

[ICamApiCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiCLDReceiver.md), 
[IDisposable](https://learn.microsoft.com/dotnet/api/system.idisposable)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault__ctor_CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_"></a> CLDRecevierWrapperDefault\(ICamApiCLDReceiver\)

Simple wrapper over [ICamApiCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiCLDReceiver.md) interface, so it can be parent to other classes,
which override only some methods. Takes the receiver over: do not use it after passing here

```csharp
public CLDRecevierWrapperDefault(ICamApiCLDReceiver receiver)
```

#### Parameters

`receiver` [ICamApiCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiCLDReceiver.md)

## Methods

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_AddComment_System_String_"></a> AddComment\(string\)

Simple implementation

```csharp
public virtual void AddComment(string comment)
```

#### Parameters

`comment` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_AddCoolant_System_Boolean_System_Int32_"></a> AddCoolant\(bool, int\)

Simple implementation

```csharp
public virtual void AddCoolant(bool onOff, int pipeNumber)
```

#### Parameters

`onOff` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`pipeNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_AddDelay_System_Double_"></a> AddDelay\(double\)

Simple implementation

```csharp
public virtual void AddDelay(double value)
```

#### Parameters

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_AddExtCyclePropBol_System_Int32_System_Boolean_"></a> AddExtCyclePropBol\(int, bool\)

Simple implementation

```csharp
public virtual void AddExtCyclePropBol(int propCode, bool propValue)
```

#### Parameters

`propCode` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`propValue` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_AddExtCyclePropFlt_System_Int32_System_Double_"></a> AddExtCyclePropFlt\(int, double\)

Simple implementation

```csharp
public virtual void AddExtCyclePropFlt(int propCode, double propValue)
```

#### Parameters

`propCode` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`propValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_AddExtCyclePropInt_System_Int32_System_Int32_"></a> AddExtCyclePropInt\(int, int\)

Simple implementation

```csharp
public virtual void AddExtCyclePropInt(int propCode, int propValue)
```

#### Parameters

`propCode` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`propValue` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_AddExtCyclePropStr_System_String_"></a> AddExtCyclePropStr\(string\)

Simple implementation

```csharp
public virtual void AddExtCyclePropStr(string propValue)
```

#### Parameters

`propValue` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_AddExtCyclePropStr_System_Int32_System_String_"></a> AddExtCyclePropStr\(int, string\)

Simple implementation

```csharp
public virtual void AddExtCyclePropStr(int propCode, string propValue)
```

#### Parameters

`propCode` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`propValue` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_AddInsert_System_String_"></a> AddInsert\(string\)

Simple implementation

```csharp
public virtual void AddInsert(string insString)
```

#### Parameters

`insString` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_AddLengthCompensation_CAMAPI_MCDFormerTypes_TLengthCompensationMode_System_Int32_"></a> AddLengthCompensation\(TLengthCompensationMode, int\)

Simple implementation

```csharp
public virtual void AddLengthCompensation(TLengthCompensationMode mode, int corrNumber)
```

#### Parameters

`mode` [TLengthCompensationMode](CAMAPI.MCDFormerTypes.TLengthCompensationMode.md)

`corrNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_AddOpStop"></a> AddOpStop\(\)

Simple implementation

```csharp
public virtual void AddOpStop()
```

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_AddPrint_System_String_"></a> AddPrint\(string\)

Simple implementation

```csharp
public virtual void AddPrint(string text)
```

#### Parameters

`text` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_AddRadiusCompensation_CAMAPI_MCDFormerTypes_TRadiusCompensationMode_System_Int32_"></a> AddRadiusCompensation\(TRadiusCompensationMode, int\)

Simple implementation

```csharp
public virtual void AddRadiusCompensation(TRadiusCompensationMode mode, int corrNumber)
```

#### Parameters

`mode` [TRadiusCompensationMode](CAMAPI.MCDFormerTypes.TRadiusCompensationMode.md)

`corrNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_AddSpindleOff"></a> AddSpindleOff\(\)

Simple implementation

```csharp
public virtual void AddSpindleOff()
```

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_AddSpindleOrient_System_Double_"></a> AddSpindleOrient\(double\)

Simple implementation

```csharp
public virtual void AddSpindleOrient(double orientationAngle)
```

#### Parameters

`orientationAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_AddSpindleSpeedOnCSS_System_Double_System_Double_System_Int32_System_Boolean_"></a> AddSpindleSpeedOnCSS\(double, double, int, bool\)

Simple implementation

```csharp
public virtual void AddSpindleSpeedOnCSS(double css, double maxRpm, int range, bool direction)
```

#### Parameters

`css` [double](https://learn.microsoft.com/dotnet/api/system.double)

`maxRpm` [double](https://learn.microsoft.com/dotnet/api/system.double)

`range` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`direction` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_AddSpindleSpeedOnRPM_System_Double_System_Int32_System_Boolean_"></a> AddSpindleSpeedOnRPM\(double, int, bool\)

Simple implementation

```csharp
public virtual void AddSpindleSpeedOnRPM(double rpm, int range, bool direction)
```

#### Parameters

`rpm` [double](https://learn.microsoft.com/dotnet/api/system.double)

`range` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`direction` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_ArcTo2d_STTypes_TST3DPoint_STTypes_TST3DPoint_CAMAPI_MCDFormerTypes_TCLDPlaneType_System_Double_System_Boolean_"></a> ArcTo2d\(TST3DPoint, TST3DPoint, TCLDPlaneType, double, bool\)

Simple implementation

```csharp
public virtual void ArcTo2d(TST3DPoint pe, TST3DPoint pc, TCLDPlaneType plane, double rc, bool canBeFull)
```

#### Parameters

`pe` [TST3DPoint](STTypes.TST3DPoint.md)

`pc` [TST3DPoint](STTypes.TST3DPoint.md)

`plane` [TCLDPlaneType](CAMAPI.MCDFormerTypes.TCLDPlaneType.md)

`rc` [double](https://learn.microsoft.com/dotnet/api/system.double)

`canBeFull` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_ArcTo3d_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_System_Double_System_Boolean_"></a> ArcTo3d\(TST3DPoint, TST3DPoint, TST3DPoint, double, bool\)

Simple implementation

```csharp
public virtual void ArcTo3d(TST3DPoint pe, TST3DPoint pc, TST3DPoint nc, double rc, bool canBeFull)
```

#### Parameters

`pe` [TST3DPoint](STTypes.TST3DPoint.md)

`pc` [TST3DPoint](STTypes.TST3DPoint.md)

`nc` [TST3DPoint](STTypes.TST3DPoint.md)

`rc` [double](https://learn.microsoft.com/dotnet/api/system.double)

`canBeFull` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_ArcTo5d_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_System_Double_System_Boolean_"></a> ArcTo5d\(TST3DPoint, TST3DPoint, TST3DPoint, TST3DPoint, double, bool\)

Simple implementation

```csharp
public virtual void ArcTo5d(TST3DPoint pe, TST3DPoint ne, TST3DPoint pc, TST3DPoint nc, double rc, bool canBeFull)
```

#### Parameters

`pe` [TST3DPoint](STTypes.TST3DPoint.md)

`ne` [TST3DPoint](STTypes.TST3DPoint.md)

`pc` [TST3DPoint](STTypes.TST3DPoint.md)

`nc` [TST3DPoint](STTypes.TST3DPoint.md)

`rc` [double](https://learn.microsoft.com/dotnet/api/system.double)

`canBeFull` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_ArcTo6d_STTypes_TST3DMatrix_STTypes_TST3DPoint_STTypes_TST3DPoint_System_Double_System_Boolean_"></a> ArcTo6d\(TST3DMatrix, TST3DPoint, TST3DPoint, double, bool\)

Simple implementation

```csharp
public virtual void ArcTo6d(TST3DMatrix pe, TST3DPoint pc, TST3DPoint nc, double rc, bool canBeFull)
```

#### Parameters

`pe` [TST3DMatrix](STTypes.TST3DMatrix.md)

`pc` [TST3DPoint](STTypes.TST3DPoint.md)

`nc` [TST3DPoint](STTypes.TST3DPoint.md)

`rc` [double](https://learn.microsoft.com/dotnet/api/system.double)

`canBeFull` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_BeginExtCycle_System_Int32_System_Int32_System_String_"></a> BeginExtCycle\(int, int, string\)

Simple implementation

```csharp
public virtual void BeginExtCycle(int subCommands, int subType, string comment)
```

#### Parameters

`subCommands` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`subType` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`comment` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_BeginItem_CAMAPI_MCDFormerTypes_TCLDItemType_System_String_System_String_"></a> BeginItem\(TCLDItemType, string, string\)

Simple implementation

```csharp
public virtual void BeginItem(TCLDItemType itemType, string id, string itemCaption)
```

#### Parameters

`itemType` [TCLDItemType](CAMAPI.MCDFormerTypes.TCLDItemType.md)

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`itemCaption` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_CutTo_STTypes_TST3DPoint_"></a> CutTo\(TST3DPoint\)

Simple implementation

```csharp
public virtual void CutTo(TST3DPoint p)
```

#### Parameters

`p` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_CutTo5d_STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> CutTo5d\(TST3DPoint, TST3DPoint\)

Simple implementation

```csharp
public virtual void CutTo5d(TST3DPoint p, TST3DPoint n)
```

#### Parameters

`p` [TST3DPoint](STTypes.TST3DPoint.md)

`n` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_CutTo6d_STTypes_TST3DMatrix_"></a> CutTo6d\(TST3DMatrix\)

Simple implementation

```csharp
public virtual void CutTo6d(TST3DMatrix p)
```

#### Parameters

`p` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_Dispose"></a> Dispose\(\)

Dispose COM object

```csharp
public virtual void Dispose()
```

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_EndExtCycle"></a> EndExtCycle\(\)

Simple implementation

```csharp
public virtual void EndExtCycle()
```

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_EndItem"></a> EndItem\(\)

Simple implementation

```csharp
public virtual void EndItem()
```

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_MultiArcTo6d_STTypes_TST3DMatrix_STTypes_TST3DMatrix_"></a> MultiArcTo6d\(TST3DMatrix, TST3DMatrix\)

Simple implementation

```csharp
public virtual void MultiArcTo6d(TST3DMatrix pm, TST3DMatrix pe)
```

#### Parameters

`pm` [TST3DMatrix](STTypes.TST3DMatrix.md)

`pe` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_OutEffector_System_Int32_System_Boolean_"></a> OutEffector\(int, bool\)

Simple implementation

```csharp
public virtual void OutEffector(int effectorId, bool value)
```

#### Parameters

`effectorId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_OutFeed_System_Int32_System_Double_System_Boolean_"></a> OutFeed\(int, double, bool\)

Simple implementation

```csharp
public virtual void OutFeed(int feed, double value, bool mpm)
```

#### Parameters

`feed` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`mpm` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_OutPercentFeed_System_Int32_System_Double_"></a> OutPercentFeed\(int, double\)

Simple implementation

```csharp
public virtual void OutPercentFeed(int feed, double percent)
```

#### Parameters

`feed` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`percent` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_OutPower_System_Int32_System_Double_"></a> OutPower\(int, double\)

Simple implementation

```csharp
public virtual void OutPower(int power, double value)
```

#### Parameters

`power` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_OutStandardFeed_System_Int32_"></a> OutStandardFeed\(int\)

Simple implementation

```csharp
public virtual void OutStandardFeed(int feed)
```

#### Parameters

`feed` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_SetCurrentPlane_CAMAPI_MCDFormerTypes_TCLDPlaneType_"></a> SetCurrentPlane\(TCLDPlaneType\)

Simple implementation

```csharp
public virtual void SetCurrentPlane(TCLDPlaneType plane)
```

#### Parameters

`plane` [TCLDPlaneType](CAMAPI.MCDFormerTypes.TCLDPlaneType.md)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_SetGeomLCS_STTypes_TST3DMatrix_"></a> SetGeomLCS\(TST3DMatrix\)

Simple implementation

```csharp
public virtual void SetGeomLCS(TST3DMatrix matrix)
```

#### Parameters

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_CLDRecevierWrapperDefault_SetToolContactData_System_Boolean_STTypes_TST3DPoint_"></a> SetToolContactData\(bool, TST3DPoint\)

Simple implementation

```csharp
public virtual void SetToolContactData(bool isExists, TST3DPoint cn)
```

#### Parameters

`isExists` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`cn` [TST3DPoint](STTypes.TST3DPoint.md)

