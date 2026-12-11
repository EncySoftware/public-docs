# <a id="STNCInterpreter_INCT_AddOriginByPhysicAxes"></a> Interface INCT\_AddOriginByPhysicAxes

Namespace: [STNCInterpreter](STNCInterpreter.md)  
Assembly: STNCInterpreter.dll  

```csharp
[Guid("4AE3BF86-234B-4E15-84DF-45BB2BCEAC01")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface INCT_AddOriginByPhysicAxes
```

## Methods

### <a id="STNCInterpreter_INCT_AddOriginByPhysicAxes_AddOriginByPhysicAxes_STNCInterpreter_TNC3DPoint_System_Int32_System_Int32_System_Int32_System_Double_System_Double_System_Double_STNCInterpreter_TNCSPositioningMode_"></a> AddOriginByPhysicAxes\(TNC3DPoint, int, int, int, double, double, double, TNCSPositioningMode\)

```csharp
void AddOriginByPhysicAxes(TNC3DPoint Shift, int AxisIndex1, int AxisIndex2, int AxisIndex3, double Ang1, double Ang2, double Ang3, TNCSPositioningMode PositioningMode)
```

#### Parameters

`Shift` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`AxisIndex1` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`AxisIndex2` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`AxisIndex3` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Ang1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Ang2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Ang3` [double](https://learn.microsoft.com/dotnet/api/system.double)

`PositioningMode` [TNCSPositioningMode](STNCInterpreter.TNCSPositioningMode.md)

