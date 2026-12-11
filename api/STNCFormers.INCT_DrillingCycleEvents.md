# <a id="STNCFormers_INCT_DrillingCycleEvents"></a> Interface INCT\_DrillingCycleEvents

Namespace: [STNCFormers](STNCFormers.md)  
Assembly: STNCFormers.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("07CF190A-11C4-45FB-9B46-5B9C9E1CC818")]
public interface INCT_DrillingCycleEvents
```

## Methods

### <a id="STNCFormers_INCT_DrillingCycleEvents_AfterMove_STNCFormers_TNCDrillingCycleMoveType_STNCInterpreter_TNC3DPoint_STNCInterpreter_TNCFeedType_"></a> AfterMove\(TNCDrillingCycleMoveType, TNC3DPoint, TNCFeedType\)

```csharp
void AfterMove(TNCDrillingCycleMoveType MoveType, TNC3DPoint Point, TNCFeedType Feed)
```

#### Parameters

`MoveType` [TNCDrillingCycleMoveType](STNCFormers.TNCDrillingCycleMoveType.md)

`Point` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`Feed` [TNCFeedType](STNCInterpreter.TNCFeedType.md)

### <a id="STNCFormers_INCT_DrillingCycleEvents_BeforeMove_STNCFormers_TNCDrillingCycleMoveType_STNCInterpreter_TNC3DPoint_STNCInterpreter_TNCFeedType_"></a> BeforeMove\(TNCDrillingCycleMoveType, TNC3DPoint, TNCFeedType\)

```csharp
void BeforeMove(TNCDrillingCycleMoveType MoveType, TNC3DPoint Point, TNCFeedType Feed)
```

#### Parameters

`MoveType` [TNCDrillingCycleMoveType](STNCFormers.TNCDrillingCycleMoveType.md)

`Point` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`Feed` [TNCFeedType](STNCInterpreter.TNCFeedType.md)

### <a id="STNCFormers_INCT_DrillingCycleEvents_OnMove_STNCFormers_TNCDrillingCycleMoveType_STNCInterpreter_TNC3DPoint__STNCInterpreter_TNCFeedType__System_Boolean__"></a> OnMove\(TNCDrillingCycleMoveType, ref TNC3DPoint, ref TNCFeedType, ref bool\)

```csharp
void OnMove(TNCDrillingCycleMoveType MoveType, ref TNC3DPoint Point, ref TNCFeedType Feed, ref bool Handled)
```

#### Parameters

`MoveType` [TNCDrillingCycleMoveType](STNCFormers.TNCDrillingCycleMoveType.md)

`Point` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`Feed` [TNCFeedType](STNCInterpreter.TNCFeedType.md)

`Handled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

