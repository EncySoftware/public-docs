# <a id="STNCFormers_INCT_MillingCycleEvents"></a> Interface INCT\_MillingCycleEvents

Namespace: [STNCFormers](STNCFormers.md)  
Assembly: STNCFormers.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("1115AAB5-947F-40FE-B26E-184920D677D4")]
public interface INCT_MillingCycleEvents
```

## Methods

### <a id="STNCFormers_INCT_MillingCycleEvents_AfterMove_STNCFormers_TNCMillingCycleMoveType_STNCInterpreter_TNC3DPoint_STNCInterpreter_TNCFeedType_"></a> AfterMove\(TNCMillingCycleMoveType, TNC3DPoint, TNCFeedType\)

```csharp
void AfterMove(TNCMillingCycleMoveType MoveType, TNC3DPoint Point, TNCFeedType Feed)
```

#### Parameters

`MoveType` [TNCMillingCycleMoveType](STNCFormers.TNCMillingCycleMoveType.md)

`Point` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`Feed` [TNCFeedType](STNCInterpreter.TNCFeedType.md)

### <a id="STNCFormers_INCT_MillingCycleEvents_BeforeMove_STNCFormers_TNCMillingCycleMoveType_STNCInterpreter_TNC3DPoint_STNCInterpreter_TNCFeedType_"></a> BeforeMove\(TNCMillingCycleMoveType, TNC3DPoint, TNCFeedType\)

```csharp
void BeforeMove(TNCMillingCycleMoveType MoveType, TNC3DPoint Point, TNCFeedType Feed)
```

#### Parameters

`MoveType` [TNCMillingCycleMoveType](STNCFormers.TNCMillingCycleMoveType.md)

`Point` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`Feed` [TNCFeedType](STNCInterpreter.TNCFeedType.md)

### <a id="STNCFormers_INCT_MillingCycleEvents_OnArc_STNCFormers_TNCMillingCycleMoveType_STNCInterpreter_TNC3DPoint__STNCInterpreter_TNC3DPoint__System_Double__STNCInterpreter_TNCFeedType__System_Boolean__"></a> OnArc\(TNCMillingCycleMoveType, ref TNC3DPoint, ref TNC3DPoint, ref double, ref TNCFeedType, ref bool\)

```csharp
void OnArc(TNCMillingCycleMoveType MoveType, ref TNC3DPoint Center, ref TNC3DPoint Point, ref double Radius, ref TNCFeedType Feed, ref bool Handled)
```

#### Parameters

`MoveType` [TNCMillingCycleMoveType](STNCFormers.TNCMillingCycleMoveType.md)

`Center` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`Point` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Feed` [TNCFeedType](STNCInterpreter.TNCFeedType.md)

`Handled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_MillingCycleEvents_OnMove_STNCFormers_TNCMillingCycleMoveType_STNCInterpreter_TNC3DPoint__STNCInterpreter_TNCFeedType__System_Boolean__"></a> OnMove\(TNCMillingCycleMoveType, ref TNC3DPoint, ref TNCFeedType, ref bool\)

```csharp
void OnMove(TNCMillingCycleMoveType MoveType, ref TNC3DPoint Point, ref TNCFeedType Feed, ref bool Handled)
```

#### Parameters

`MoveType` [TNCMillingCycleMoveType](STNCFormers.TNCMillingCycleMoveType.md)

`Point` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`Feed` [TNCFeedType](STNCInterpreter.TNCFeedType.md)

`Handled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

