# <a id="STNCCustomInterpreter_INCT_CustomParameters"></a> Interface INCT\_CustomParameters

Namespace: [STNCCustomInterpreter](STNCCustomInterpreter.md)  
Assembly: STNCCustomInterpreter.dll  

```csharp
[Guid("936350E7-9552-48AF-AF0E-D687EEC61654")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface INCT_CustomParameters
```

## Properties

### <a id="STNCCustomInterpreter_INCT_CustomParameters_Childs_System_Int32_"></a> Childs\[int\]

```csharp
INCT_CustomParameter Childs[int Index] { get; }
```

#### Property Value

 [INCT\_CustomParameter](STNCCustomInterpreter.INCT\_CustomParameter.md)

### <a id="STNCCustomInterpreter_INCT_CustomParameters_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCCustomInterpreter_INCT_CustomParameters_ChildsByName_System_String_"></a> this\[string\]

```csharp
INCT_CustomParameter this[string Name] { get; }
```

#### Property Value

 [INCT\_CustomParameter](STNCCustomInterpreter.INCT\_CustomParameter.md)

