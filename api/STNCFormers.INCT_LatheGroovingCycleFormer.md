# <a id="STNCFormers_INCT_LatheGroovingCycleFormer"></a> Interface INCT\_LatheGroovingCycleFormer

Namespace: [STNCFormers](STNCFormers.md)  
Assembly: STNCFormers.dll  

```csharp
[Guid("C3B13212-17F6-4004-BBB3-D8BDC5BABDCE")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface INCT_LatheGroovingCycleFormer
```

## Properties

### <a id="STNCFormers_INCT_LatheGroovingCycleFormer_AxisIndexes"></a> AxisIndexes

```csharp
TNCLCAxisIndexes AxisIndexes { get; set; }
```

#### Property Value

 [TNCLCAxisIndexes](STNCFormers.TNCLCAxisIndexes.md)

### <a id="STNCFormers_INCT_LatheGroovingCycleFormer_EndPoint"></a> EndPoint

```csharp
TNC2DPoint EndPoint { get; set; }
```

#### Property Value

 [TNC2DPoint](STNCFormers.TNC2DPoint.md)

### <a id="STNCFormers_INCT_LatheGroovingCycleFormer_Events"></a> Events

```csharp
object Events { get; set; }
```

#### Property Value

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="STNCFormers_INCT_LatheGroovingCycleFormer_Feedrate"></a> Feedrate

```csharp
double Feedrate { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheGroovingCycleFormer_FullReturnDist"></a> FullReturnDist

```csharp
double FullReturnDist { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheGroovingCycleFormer_GrooveDirection"></a> GrooveDirection

```csharp
TNCGrooveDirection GrooveDirection { get; set; }
```

#### Property Value

 [TNCGrooveDirection](STNCFormers.TNCGrooveDirection.md)

### <a id="STNCFormers_INCT_LatheGroovingCycleFormer_MPM"></a> MPM

```csharp
bool MPM { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_LatheGroovingCycleFormer_PlungeStep"></a> PlungeStep

```csharp
double PlungeStep { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheGroovingCycleFormer_RapidLevel"></a> RapidLevel

```csharp
double RapidLevel { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheGroovingCycleFormer_ReturnDistance"></a> ReturnDistance

```csharp
double ReturnDistance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheGroovingCycleFormer_ReturnDistanceInsidePlungeStep"></a> ReturnDistanceInsidePlungeStep

```csharp
bool ReturnDistanceInsidePlungeStep { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_LatheGroovingCycleFormer_SafeDist"></a> SafeDist

```csharp
double SafeDist { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheGroovingCycleFormer_StartPoint"></a> StartPoint

```csharp
TNC2DPoint StartPoint { get; set; }
```

#### Property Value

 [TNC2DPoint](STNCFormers.TNC2DPoint.md)

### <a id="STNCFormers_INCT_LatheGroovingCycleFormer_Step"></a> Step

```csharp
double Step { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="STNCFormers_INCT_LatheGroovingCycleFormer_MakeWorkpath"></a> MakeWorkpath\(\)

```csharp
void MakeWorkpath()
```

