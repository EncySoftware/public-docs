# <a id="STNCCustomInterpreter_INCT_CustomParameter"></a> Interface INCT\_CustomParameter

Namespace: [STNCCustomInterpreter](STNCCustomInterpreter.md)  
Assembly: STNCCustomInterpreter.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("9365341B-9C20-4C00-AD43-F6728334093D")]
public interface INCT_CustomParameter : INCT_CustomParameters
```

#### Implements

[INCT\_CustomParameters](STNCCustomInterpreter.INCT\_CustomParameters.md)

## Properties

### <a id="STNCCustomInterpreter_INCT_CustomParameter_Childs_System_Int32_"></a> Childs\[int\]

```csharp
INCT_CustomParameter Childs[int Index] { get; }
```

#### Property Value

 [INCT\_CustomParameter](STNCCustomInterpreter.INCT\_CustomParameter.md)

### <a id="STNCCustomInterpreter_INCT_CustomParameter_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCCustomInterpreter_INCT_CustomParameter_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STNCCustomInterpreter_INCT_CustomParameter_ParamType"></a> ParamType

```csharp
TCustomParameterType ParamType { get; }
```

#### Property Value

 [TCustomParameterType](STNCCustomInterpreter.TCustomParameterType.md)

### <a id="STNCCustomInterpreter_INCT_CustomParameter_ChildsByName_System_String_"></a> this\[string\]

```csharp
INCT_CustomParameter this[string Name] { get; }
```

#### Property Value

 [INCT\_CustomParameter](STNCCustomInterpreter.INCT\_CustomParameter.md)

