# <a id="STNCFormers_INCT_CircularMotionFormer"></a> Interface INCT\_CircularMotionFormer

Namespace: [STNCFormers](STNCFormers.md)  
Assembly: STNCFormers.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("20639CAB-AB07-4D8A-9FBA-522F7DD59FB6")]
public interface INCT_CircularMotionFormer
```

## Methods

### <a id="STNCFormers_INCT_CircularMotionFormer_InitBlock"></a> InitBlock\(\)

```csharp
void InitBlock()
```

### <a id="STNCFormers_INCT_CircularMotionFormer_InitCenterPoint"></a> InitCenterPoint\(\)

```csharp
void InitCenterPoint()
```

### <a id="STNCFormers_INCT_CircularMotionFormer_MakeWorkpath_STNCInterpreter_TNCPlaneType_"></a> MakeWorkpath\(TNCPlaneType\)

```csharp
void MakeWorkpath(TNCPlaneType LastPlane)
```

#### Parameters

`LastPlane` [TNCPlaneType](STNCInterpreter.TNCPlaneType.md)

### <a id="STNCFormers_INCT_CircularMotionFormer_SetCenterPoint_System_Boolean_STNCFormers_TNCAxisType_System_Double_"></a> SetCenterPoint\(bool, TNCAxisType, double\)

```csharp
void SetCenterPoint(bool Abs, TNCAxisType AxisType, double Value)
```

#### Parameters

`Abs` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`AxisType` [TNCAxisType](STNCFormers.TNCAxisType.md)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_CircularMotionFormer_SetConstructMode_STNCFormers_TNCConstructArcMode_"></a> SetConstructMode\(TNCConstructArcMode\)

```csharp
void SetConstructMode(TNCConstructArcMode Mode)
```

#### Parameters

`Mode` [TNCConstructArcMode](STNCFormers.TNCConstructArcMode.md)

### <a id="STNCFormers_INCT_CircularMotionFormer_SetEndPoint_System_Boolean_STNCFormers_TNCAxisType_System_Double_"></a> SetEndPoint\(bool, TNCAxisType, double\)

```csharp
void SetEndPoint(bool Abs, TNCAxisType AxisType, double Value)
```

#### Parameters

`Abs` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`AxisType` [TNCAxisType](STNCFormers.TNCAxisType.md)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_CircularMotionFormer_SetEndPointByAngle_STNCInterpreter_TNCPlaneType_System_Double_"></a> SetEndPointByAngle\(TNCPlaneType, double\)

```csharp
void SetEndPointByAngle(TNCPlaneType Plane, double Angle)
```

#### Parameters

`Plane` [TNCPlaneType](STNCInterpreter.TNCPlaneType.md)

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_CircularMotionFormer_SetMode_STNCFormers_TNCCircularMode_"></a> SetMode\(TNCCircularMode\)

```csharp
void SetMode(TNCCircularMode Mode)
```

#### Parameters

`Mode` [TNCCircularMode](STNCFormers.TNCCircularMode.md)

### <a id="STNCFormers_INCT_CircularMotionFormer_SetRadius_System_Double_"></a> SetRadius\(double\)

```csharp
void SetRadius(double Value)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

