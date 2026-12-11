# <a id="STNCInterpreter_INCT_Kernel2"></a> Interface INCT\_Kernel2

Namespace: [STNCInterpreter](STNCInterpreter.md)  
Assembly: STNCInterpreter.dll  

```csharp
[Guid("DAEBDC3E-F9DA-405A-B86A-0458E4749DA4")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface INCT_Kernel2 : INCT_Kernel
```

#### Implements

[INCT\_Kernel](STNCInterpreter.INCT\_Kernel.md)

## Properties

### <a id="STNCInterpreter_INCT_Kernel2_IsContourMode"></a> IsContourMode

```csharp
bool IsContourMode { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_Kernel2_ProgramManager"></a> ProgramManager

```csharp
INCT_ProgramManager ProgramManager { get; }
```

#### Property Value

 [INCT\_ProgramManager](STNCInterpreter.INCT\_ProgramManager.md)

## Methods

### <a id="STNCInterpreter_INCT_Kernel2_DoSubprogram_STNCInterpreter_INCT_Program_System_Int32_"></a> DoSubprogram\(INCT\_Program, int\)

```csharp
void DoSubprogram(INCT_Program NCProgram, int Count)
```

#### Parameters

`NCProgram` [INCT\_Program](STNCInterpreter.INCT\_Program.md)

`Count` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_Kernel2_InterpreteContour_STNCInterpreter_INCT_Program_System_Object_"></a> InterpreteContour\(INCT\_Program, object\)

```csharp
void InterpreteContour(INCT_Program NCProgram, object Contour)
```

#### Parameters

`NCProgram` [INCT\_Program](STNCInterpreter.INCT\_Program.md)

`Contour` [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="STNCInterpreter_INCT_Kernel2_Log_System_String_STNCInterpreter_TNCMessageType_"></a> Log\(string, TNCMessageType\)

```csharp
void Log(string Msg, TNCMessageType MsgType)
```

#### Parameters

`Msg` [string](https://learn.microsoft.com/dotnet/api/system.string)

`MsgType` [TNCMessageType](STNCInterpreter.TNCMessageType.md)

### <a id="STNCInterpreter_INCT_Kernel2_Notify_System_String_STNCInterpreter_TNCMessageType_"></a> Notify\(string, TNCMessageType\)

```csharp
void Notify(string Msg, TNCMessageType MsgType)
```

#### Parameters

`Msg` [string](https://learn.microsoft.com/dotnet/api/system.string)

`MsgType` [TNCMessageType](STNCInterpreter.TNCMessageType.md)

