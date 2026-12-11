# <a id="STNCInterpreter_INCT_AddOriginByShiftAndRotate"></a> Interface INCT\_AddOriginByShiftAndRotate

Namespace: [STNCInterpreter](STNCInterpreter.md)  
Assembly: STNCInterpreter.dll  

```csharp
[Guid("064C0563-EEC8-45F2-A3F1-D5BB0820BEC0")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface INCT_AddOriginByShiftAndRotate
```

## Methods

### <a id="STNCInterpreter_INCT_AddOriginByShiftAndRotate_AddOriginByShiftAndRotate_STNCInterpreter_TNC3DPoint_System_Double_System_Double_System_Double_STNCInterpreter_TNCEulerAnglesConvention_System_Boolean_System_Boolean_STNCInterpreter_TNCSPositioningMode_STNCInterpreter_TNCAddOriginFlipMode_"></a> AddOriginByShiftAndRotate\(TNC3DPoint, double, double, double, TNCEulerAnglesConvention, bool, bool, TNCSPositioningMode, TNCAddOriginFlipMode\)

```csharp
void AddOriginByShiftAndRotate(TNC3DPoint Shift, double Ang1, double Ang2, double Ang3, TNCEulerAnglesConvention Convention, bool RotationsAroundMovableAxes, bool AnglesInDegrees, TNCSPositioningMode PositioningMode, TNCAddOriginFlipMode FlipMode)
```

#### Parameters

`Shift` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`Ang1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Ang2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Ang3` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Convention` [TNCEulerAnglesConvention](STNCInterpreter.TNCEulerAnglesConvention.md)

`RotationsAroundMovableAxes` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`AnglesInDegrees` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`PositioningMode` [TNCSPositioningMode](STNCInterpreter.TNCSPositioningMode.md)

`FlipMode` [TNCAddOriginFlipMode](STNCInterpreter.TNCAddOriginFlipMode.md)

