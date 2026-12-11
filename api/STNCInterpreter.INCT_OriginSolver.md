# <a id="STNCInterpreter_INCT_OriginSolver"></a> Interface INCT\_OriginSolver

Namespace: [STNCInterpreter](STNCInterpreter.md)  
Assembly: STNCInterpreter.dll  

```csharp
[Guid("C73AF763-0800-4F43-95E6-BB33F92887F0")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface INCT_OriginSolver
```

## Methods

### <a id="STNCInterpreter_INCT_OriginSolver_CalculateOriginSolutions_STNCInterpreter_TNC3DPoint_System_Double_System_Double_System_Double_STNCInterpreter_TNCEulerAnglesConvention_System_Boolean_System_Boolean_"></a> CalculateOriginSolutions\(TNC3DPoint, double, double, double, TNCEulerAnglesConvention, bool, bool\)

```csharp
void CalculateOriginSolutions(TNC3DPoint Shift, double Ang1, double Ang2, double Ang3, TNCEulerAnglesConvention Convention, bool RotationsAroundMovableAxes, bool AnglesInDegrees)
```

#### Parameters

`Shift` [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

`Ang1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Ang2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Ang3` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Convention` [TNCEulerAnglesConvention](STNCInterpreter.TNCEulerAnglesConvention.md)

`RotationsAroundMovableAxes` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`AnglesInDegrees` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_OriginSolver_GetFirstRotaryAxisAfterCurrentTool"></a> GetFirstRotaryAxisAfterCurrentTool\(\)

```csharp
int GetFirstRotaryAxisAfterCurrentTool()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_OriginSolver_GetLastRotaryAxisFromCurrentWorkpiece"></a> GetLastRotaryAxisFromCurrentWorkpiece\(\)

```csharp
int GetLastRotaryAxisFromCurrentWorkpiece()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_OriginSolver_GetOriginSolutionAxisValue_STNCInterpreter_TNCAddOriginFlipMode_System_Int32_"></a> GetOriginSolutionAxisValue\(TNCAddOriginFlipMode, int\)

```csharp
double GetOriginSolutionAxisValue(TNCAddOriginFlipMode FlipMode, int AxisIndex)
```

#### Parameters

`FlipMode` [TNCAddOriginFlipMode](STNCInterpreter.TNCAddOriginFlipMode.md)

`AxisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCInterpreter_INCT_OriginSolver_GetOriginSolutionState_STNCInterpreter_TNCAddOriginFlipMode_"></a> GetOriginSolutionState\(TNCAddOriginFlipMode\)

```csharp
TNCOriginSolutionState GetOriginSolutionState(TNCAddOriginFlipMode FlipMode)
```

#### Parameters

`FlipMode` [TNCAddOriginFlipMode](STNCInterpreter.TNCAddOriginFlipMode.md)

#### Returns

 [TNCOriginSolutionState](STNCInterpreter.TNCOriginSolutionState.md)

