# <a id="STNCFormers_INCT_LatheCycleEvents"></a> Interface INCT\_LatheCycleEvents

Namespace: [STNCFormers](STNCFormers.md)  
Assembly: STNCFormers.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("27AAC19A-055F-4899-BD4E-14A7277F9CD6")]
public interface INCT_LatheCycleEvents
```

## Methods

### <a id="STNCFormers_INCT_LatheCycleEvents_AfterMove_STNCFormers_TNCLatheCycleMoveType_STNCFormers_TNC2DPoint_STNCInterpreter_TNCFeedType_"></a> AfterMove\(TNCLatheCycleMoveType, TNC2DPoint, TNCFeedType\)

```csharp
void AfterMove(TNCLatheCycleMoveType MoveType, TNC2DPoint Point, TNCFeedType Feed)
```

#### Parameters

`MoveType` [TNCLatheCycleMoveType](STNCFormers.TNCLatheCycleMoveType.md)

`Point` [TNC2DPoint](STNCFormers.TNC2DPoint.md)

`Feed` [TNCFeedType](STNCInterpreter.TNCFeedType.md)

### <a id="STNCFormers_INCT_LatheCycleEvents_BeforeMove_STNCFormers_TNCLatheCycleMoveType_STNCFormers_TNC2DPoint_STNCInterpreter_TNCFeedType_"></a> BeforeMove\(TNCLatheCycleMoveType, TNC2DPoint, TNCFeedType\)

```csharp
void BeforeMove(TNCLatheCycleMoveType MoveType, TNC2DPoint Point, TNCFeedType Feed)
```

#### Parameters

`MoveType` [TNCLatheCycleMoveType](STNCFormers.TNCLatheCycleMoveType.md)

`Point` [TNC2DPoint](STNCFormers.TNC2DPoint.md)

`Feed` [TNCFeedType](STNCInterpreter.TNCFeedType.md)

### <a id="STNCFormers_INCT_LatheCycleEvents_OnMove_STNCFormers_TNCLatheCycleMoveType_STNCFormers_TNC2DPoint__STNCInterpreter_TNCFeedType__System_Boolean__"></a> OnMove\(TNCLatheCycleMoveType, ref TNC2DPoint, ref TNCFeedType, ref bool\)

```csharp
void OnMove(TNCLatheCycleMoveType MoveType, ref TNC2DPoint Point, ref TNCFeedType Feed, ref bool Handled)
```

#### Parameters

`MoveType` [TNCLatheCycleMoveType](STNCFormers.TNCLatheCycleMoveType.md)

`Point` [TNC2DPoint](STNCFormers.TNC2DPoint.md)

`Feed` [TNCFeedType](STNCInterpreter.TNCFeedType.md)

`Handled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

