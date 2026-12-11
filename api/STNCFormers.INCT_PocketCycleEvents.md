# <a id="STNCFormers_INCT_PocketCycleEvents"></a> Interface INCT\_PocketCycleEvents

Namespace: [STNCFormers](STNCFormers.md)  
Assembly: STNCFormers.dll  

```csharp
[Guid("D527DA74-34B5-4310-B938-4AC6D7D8E304")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface INCT_PocketCycleEvents
```

## Methods

### <a id="STNCFormers_INCT_PocketCycleEvents_AfterMove_STNCFormers_TNCPocketCycleMoveType_STNCInterpreter_TNC3DPoint_STNCInterpreter_TNCFeedType_"></a> AfterMove\(TNCPocketCycleMoveType, TNC3DPoint, TNCFeedType\)

```csharp
void AfterMove(TNCPocketCycleMoveType MoveType, TNC3DPoint Point, TNCFeedType Feed)
```

#### Parameters

`MoveType` [TNCPocketCycleMoveType](STNCFormers.TNCPocketCycleMoveType.md)

`Point` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`Feed` [TNCFeedType](STNCInterpreter.TNCFeedType.md)

### <a id="STNCFormers_INCT_PocketCycleEvents_BeforeMove_STNCFormers_TNCPocketCycleMoveType_STNCInterpreter_TNC3DPoint_STNCInterpreter_TNCFeedType_"></a> BeforeMove\(TNCPocketCycleMoveType, TNC3DPoint, TNCFeedType\)

```csharp
void BeforeMove(TNCPocketCycleMoveType MoveType, TNC3DPoint Point, TNCFeedType Feed)
```

#### Parameters

`MoveType` [TNCPocketCycleMoveType](STNCFormers.TNCPocketCycleMoveType.md)

`Point` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`Feed` [TNCFeedType](STNCInterpreter.TNCFeedType.md)

### <a id="STNCFormers_INCT_PocketCycleEvents_OnMove_STNCFormers_TNCPocketCycleMoveType_STNCInterpreter_TNC3DPoint__STNCInterpreter_TNCFeedType__System_Boolean__"></a> OnMove\(TNCPocketCycleMoveType, ref TNC3DPoint, ref TNCFeedType, ref bool\)

```csharp
void OnMove(TNCPocketCycleMoveType MoveType, ref TNC3DPoint Point, ref TNCFeedType Feed, ref bool Handled)
```

#### Parameters

`MoveType` [TNCPocketCycleMoveType](STNCFormers.TNCPocketCycleMoveType.md)

`Point` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`Feed` [TNCFeedType](STNCInterpreter.TNCFeedType.md)

`Handled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

