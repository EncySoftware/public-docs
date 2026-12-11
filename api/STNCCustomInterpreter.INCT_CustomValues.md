# <a id="STNCCustomInterpreter_INCT_CustomValues"></a> Interface INCT\_CustomValues

Namespace: [STNCCustomInterpreter](STNCCustomInterpreter.md)  
Assembly: STNCCustomInterpreter.dll  

```csharp
[Guid("BDC08001-B011-4632-A92D-8F0CCD90E5EE")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface INCT_CustomValues
```

## Properties

### <a id="STNCCustomInterpreter_INCT_CustomValues_Childs_System_Int32_"></a> Childs\[int\]

```csharp
INCT_CustomValue Childs[int Index] { get; }
```

#### Property Value

 [INCT\_CustomValue](STNCCustomInterpreter.INCT\_CustomValue.md)

### <a id="STNCCustomInterpreter_INCT_CustomValues_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCCustomInterpreter_INCT_CustomValues_ChildsByName_System_String_"></a> this\[string\]

```csharp
INCT_CustomValue this[string Name] { get; }
```

#### Property Value

 [INCT\_CustomValue](STNCCustomInterpreter.INCT\_CustomValue.md)

