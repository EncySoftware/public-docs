# <a id="DotNet_Interpreter_Helper_Spindle"></a> Class Spindle

Namespace: [DotNet.Interpreter.Helper](DotNet.Interpreter.Helper.md)  
Assembly: DotNet.Interpreter.Helper.dll  

Class for controlling the machine spindle.
Responsible for setting speed, direction, spindle operation mode and executing commands.

```csharp
public class Spindle
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Spindle](DotNet.Interpreter.Helper.Spindle.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="DotNet_Interpreter_Helper_Spindle__ctor"></a> Spindle\(\)

```csharp
public Spindle()
```

## Properties

### <a id="DotNet_Interpreter_Helper_Spindle_CSS"></a> CSS

Flag indicating operation in constant surface speed (CSS) mode

```csharp
public bool CSS { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Remarks

<code>true</code> - constant surface speed (CSS) mode
        <p><code>false</code> - constant revolutions per minute (RPM) mode</p>

### <a id="DotNet_Interpreter_Helper_Spindle_Command"></a> Command

Current spindle control command.

```csharp
public TNCSpindleCommand Command { get; set; }
```

#### Property Value

 [TNCSpindleCommand](STNCInterpreter.TNCSpindleCommand.md)

### <a id="DotNet_Interpreter_Helper_Spindle_ConstantCuttingSpeedValue"></a> ConstantCuttingSpeedValue

Speed in constant surface speed (CSS) mode

```csharp
public double ConstantCuttingSpeedValue { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Remarks

Measured in meters per minute or feet per minute, depending on machine settings

### <a id="DotNet_Interpreter_Helper_Spindle_Direction"></a> Direction

Spindle rotation direction.

```csharp
public bool Direction { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Remarks

<code>true</code> = CW (ClockWise) - clockwise
        <p><code>false</code> = CCW (CounterClockWise) - counterclockwise</p>

### <a id="DotNet_Interpreter_Helper_Spindle_MaxRPM"></a> MaxRPM

Maximum speed in revolutions per minute in CSS mode

```csharp
public double MaxRPM { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Remarks

Limits the maximum spindle rotation speed in RPM
when operating in constant surface speed mode

### <a id="DotNet_Interpreter_Helper_Spindle_MaxSpeed"></a> MaxSpeed

Maximum spindle rotation speed.

```csharp
public double MaxSpeed { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="DotNet_Interpreter_Helper_Spindle_Number"></a> Number

Current spindle number.

```csharp
public int Number { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="DotNet_Interpreter_Helper_Spindle_Range"></a> Range

Spindle rotation range number.

```csharp
public int Range { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="DotNet_Interpreter_Helper_Spindle_RevolutionsPerMinuteValue"></a> RevolutionsPerMinuteValue

Spindle rotation speed in revolutions per minute (RPM) mode.

```csharp
public double RevolutionsPerMinuteValue { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="DotNet_Interpreter_Helper_Spindle_Speed"></a> Speed

Current spindle rotation speed (RPM or CSS).

```csharp
public double Speed { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="DotNet_Interpreter_Helper_Spindle_ExecuteCommand_STNCInterpreter_TNCSpindleCommand_"></a> ExecuteCommand\(TNCSpindleCommand\)

Executes a spindle control command if the state has changed.
Depending on the current command (scOn, scOff, scOrient), corresponding actions are called.
After execution, the change flag is reset.

```csharp
public void ExecuteCommand(TNCSpindleCommand command)
```

#### Parameters

`command` [TNCSpindleCommand](STNCInterpreter.TNCSpindleCommand.md)

### <a id="DotNet_Interpreter_Helper_Spindle_Initialize_STNCInterpreter_INCT_CLData_STNCInterpreter_INCT_SpindleState_"></a> Initialize\(INCT\_CLData, INCT\_SpindleState\)

Initializes a new instance of the [Spindle](DotNet.Interpreter.Helper.Spindle.md) class for spindle control.

```csharp
public void Initialize(INCT_CLData clData, INCT_SpindleState spindleState)
```

#### Parameters

`clData` [INCT\_CLData](STNCInterpreter.INCT_CLData.md)

Interface for interacting with toolpath data

`spindleState` [INCT\_SpindleState](STNCInterpreter.INCT_SpindleState.md)

Current spindle state

#### Exceptions

 [ArgumentNullException](https://learn.microsoft.com/dotnet/api/system.argumentnullexception)

If <code class="paramref">clData</code> or <code class="paramref">spindleState</code> are null.

### <a id="DotNet_Interpreter_Helper_Spindle_OrientSpindle"></a> OrientSpindle\(\)

Performs an oriented spindle stop with the current angle.

```csharp
public void OrientSpindle()
```

### <a id="DotNet_Interpreter_Helper_Spindle_OrientSpindle_System_Double_"></a> OrientSpindle\(double\)

Performs an oriented spindle stop with the specified angle.

```csharp
public void OrientSpindle(double angle)
```

#### Parameters

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

Spindle orientation angle in degrees.

### <a id="DotNet_Interpreter_Helper_Spindle_SetActiveSpindleNumber"></a> SetActiveSpindleNumber\(\)

Sets the active spindle number.

```csharp
public void SetActiveSpindleNumber()
```

### <a id="DotNet_Interpreter_Helper_Spindle_StartSpindle"></a> StartSpindle\(\)

Starts the spindle rotation with current parameters.

```csharp
public void StartSpindle()
```

### <a id="DotNet_Interpreter_Helper_Spindle_StartSpindle_System_Boolean_"></a> StartSpindle\(bool\)

Starts the spindle rotation with the specified direction.

```csharp
public void StartSpindle(bool direction)
```

#### Parameters

`direction` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Spindle rotation direction (true - clockwise, false - counterclockwise).

### <a id="DotNet_Interpreter_Helper_Spindle_StartSpindle_System_Boolean_System_Double_"></a> StartSpindle\(bool, double\)

Starts the spindle rotation with the specified direction and speed in revolutions per minute (RPM).

```csharp
public void StartSpindle(bool direction, double rpm)
```

#### Parameters

`direction` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Spindle rotation direction (true - clockwise, false - counterclockwise).

`rpm` [double](https://learn.microsoft.com/dotnet/api/system.double)

Rotation speed in revolutions per minute.

### <a id="DotNet_Interpreter_Helper_Spindle_StopSpindle"></a> StopSpindle\(\)

Stops the spindle rotation.

```csharp
public void StopSpindle()
```

