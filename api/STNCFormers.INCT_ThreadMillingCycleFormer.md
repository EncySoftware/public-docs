# <a id="STNCFormers_INCT_ThreadMillingCycleFormer"></a> Interface INCT\_ThreadMillingCycleFormer

Namespace: [STNCFormers](STNCFormers.md)  
Assembly: STNCFormers.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("C4411A58-564D-4637-8F2F-F0D3C7C85C85")]
public interface INCT_ThreadMillingCycleFormer
```

## Properties

### <a id="STNCFormers_INCT_ThreadMillingCycleFormer_AxisIndexes"></a> AxisIndexes

```csharp
TNCDCAxisIndexes AxisIndexes { get; set; }
```

#### Property Value

 [TNCDCAxisIndexes](STNCFormers.TNCDCAxisIndexes.md)

### <a id="STNCFormers_INCT_ThreadMillingCycleFormer_BottomLevel"></a> BottomLevel

```csharp
double BottomLevel { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_ThreadMillingCycleFormer_CenterPoint"></a> CenterPoint

```csharp
TNC2DPoint CenterPoint { get; set; }
```

#### Property Value

 [TNC2DPoint](STNCFormers.TNC2DPoint.md)

### <a id="STNCFormers_INCT_ThreadMillingCycleFormer_Diameter"></a> Diameter

```csharp
double Diameter { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_ThreadMillingCycleFormer_Events"></a> Events

```csharp
object Events { get; set; }
```

#### Property Value

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="STNCFormers_INCT_ThreadMillingCycleFormer_Feedrate"></a> Feedrate

```csharp
double Feedrate { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_ThreadMillingCycleFormer_MPM"></a> MPM

```csharp
bool MPM { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_ThreadMillingCycleFormer_Plane"></a> Plane

```csharp
TNCPlaneType Plane { get; set; }
```

#### Property Value

 [TNCPlaneType](STNCInterpreter.TNCPlaneType.md)

### <a id="STNCFormers_INCT_ThreadMillingCycleFormer_RapidLevel"></a> RapidLevel

```csharp
double RapidLevel { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_ThreadMillingCycleFormer_ThreadDirection"></a> ThreadDirection

```csharp
TNCCircularMode ThreadDirection { get; set; }
```

#### Property Value

 [TNCCircularMode](STNCFormers.TNCCircularMode.md)

### <a id="STNCFormers_INCT_ThreadMillingCycleFormer_ThreadStep"></a> ThreadStep

```csharp
double ThreadStep { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_ThreadMillingCycleFormer_ThreadType"></a> ThreadType

```csharp
TNCMillingThreadType ThreadType { get; set; }
```

#### Property Value

 [TNCMillingThreadType](STNCFormers.TNCMillingThreadType.md)

### <a id="STNCFormers_INCT_ThreadMillingCycleFormer_TopLevel"></a> TopLevel

```csharp
double TopLevel { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_ThreadMillingCycleFormer_TravelInOvershoot"></a> TravelInOvershoot

```csharp
double TravelInOvershoot { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_ThreadMillingCycleFormer_TravelOutOvershoot"></a> TravelOutOvershoot

```csharp
double TravelOutOvershoot { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="STNCFormers_INCT_ThreadMillingCycleFormer_MakeWorkpath"></a> MakeWorkpath\(\)

```csharp
void MakeWorkpath()
```

