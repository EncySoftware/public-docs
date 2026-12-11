# <a id="STNCInterpreter_INCT_Interpreter"></a> Interface INCT\_Interpreter

Namespace: [STNCInterpreter](STNCInterpreter.md)  
Assembly: STNCInterpreter.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("3692B7BE-D814-40C3-AA71-DEAB06028410")]
public interface INCT_Interpreter
```

## Methods

### <a id="STNCInterpreter_INCT_Interpreter_AfterInterprete"></a> AfterInterprete\(\)

```csharp
void AfterInterprete()
```

### <a id="STNCInterpreter_INCT_Interpreter_BeforeInterprete"></a> BeforeInterprete\(\)

```csharp
void BeforeInterprete()
```

### <a id="STNCInterpreter_INCT_Interpreter_DefineRegister_System_String_System_Int32__"></a> DefineRegister\(string, out int\)

```csharp
bool DefineRegister(string Addr, out int Index)
```

#### Parameters

`Addr` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_Interpreter_EndOfProgram"></a> EndOfProgram\(\)

```csharp
bool EndOfProgram()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_Interpreter_GetIdentifier"></a> GetIdentifier\(\)

```csharp
string GetIdentifier()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STNCInterpreter_INCT_Interpreter_GetRegisters"></a> GetRegisters\(\)

```csharp
INCT_RegisterList GetRegisters()
```

#### Returns

 [INCT\_RegisterList](STNCInterpreter.INCT\_RegisterList.md)

### <a id="STNCInterpreter_INCT_Interpreter_Initialize"></a> Initialize\(\)

```csharp
void Initialize()
```

### <a id="STNCInterpreter_INCT_Interpreter_Interprete_System_Int32_"></a> Interprete\(int\)

```csharp
void Interprete(int ExecNum)
```

#### Parameters

`ExecNum` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCInterpreter_INCT_Interpreter_NextOperation"></a> NextOperation\(\)

```csharp
void NextOperation()
```

### <a id="STNCInterpreter_INCT_Interpreter_SetInterface_System_Object_"></a> SetInterface\(object\)

```csharp
void SetInterface(object Intf)
```

#### Parameters

`Intf` [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="STNCInterpreter_INCT_Interpreter_TransLine_System_String_System_Int32__System_Boolean__System_Boolean__"></a> TransLine\(string, out int, out bool, out bool\)

```csharp
void TransLine(string CurrentLine, out int ProcessedChars, out bool NextLine, out bool BreakLine)
```

#### Parameters

`CurrentLine` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ProcessedChars` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`NextLine` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`BreakLine` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

