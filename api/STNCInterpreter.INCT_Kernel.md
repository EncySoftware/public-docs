# <a id="STNCInterpreter_INCT_Kernel"></a> Interface INCT\_Kernel

Namespace: [STNCInterpreter](STNCInterpreter.md)  
Assembly: STNCInterpreter.dll  

```csharp
[Guid("B0759B28-B356-441C-9C06-24D7199E4587")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface INCT_Kernel
```

## Properties

### <a id="STNCInterpreter_INCT_Kernel_IsContourMode"></a> IsContourMode

```csharp
bool IsContourMode { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_Kernel_ProgramManager"></a> ProgramManager

```csharp
INCT_ProgramManager ProgramManager { get; }
```

#### Property Value

 [INCT\_ProgramManager](STNCInterpreter.INCT\_ProgramManager.md)

## Methods

### <a id="STNCInterpreter_INCT_Kernel_InterpreteContour_STNCInterpreter_INCT_Program_System_Object_"></a> InterpreteContour\(INCT\_Program, object\)

```csharp
void InterpreteContour(INCT_Program NCProgram, object Contour)
```

#### Parameters

`NCProgram` [INCT\_Program](STNCInterpreter.INCT\_Program.md)

`Contour` [object](https://learn.microsoft.com/dotnet/api/system.object)

