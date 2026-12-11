# <a id="STNCFormers_INCT_LatheCycleArcEvents"></a> Interface INCT\_LatheCycleArcEvents

Namespace: [STNCFormers](STNCFormers.md)  
Assembly: STNCFormers.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("ADF6642B-3157-48C7-A7C3-B6B16914C66C")]
public interface INCT_LatheCycleArcEvents
```

## Methods

### <a id="STNCFormers_INCT_LatheCycleArcEvents_OnArc_STNCFormers_TNCLatheCycleMoveType_STNCFormers_TNC2DPoint__STNCFormers_TNC2DPoint__System_Double__STNCInterpreter_TNCFeedType__System_Boolean__"></a> OnArc\(TNCLatheCycleMoveType, ref TNC2DPoint, ref TNC2DPoint, ref double, ref TNCFeedType, ref bool\)

```csharp
void OnArc(TNCLatheCycleMoveType MoveType, ref TNC2DPoint Center, ref TNC2DPoint Point, ref double Radius, ref TNCFeedType Feed, ref bool Handled)
```

#### Parameters

`MoveType` [TNCLatheCycleMoveType](STNCFormers.TNCLatheCycleMoveType.md)

`Center` [TNC2DPoint](STNCFormers.TNC2DPoint.md)

`Point` [TNC2DPoint](STNCFormers.TNC2DPoint.md)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Feed` [TNCFeedType](STNCInterpreter.TNCFeedType.md)

`Handled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

