# <a id="STNCInterpreter_INCT_BlockExecObject"></a> Interface INCT\_BlockExecObject

Namespace: [STNCInterpreter](STNCInterpreter.md)  
Assembly: STNCInterpreter.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("C1F8A31E-C05E-4A7E-AD14-7EB31CFAE356")]
public interface INCT_BlockExecObject
```

## Properties

### <a id="STNCInterpreter_INCT_BlockExecObject_ExecParam"></a> ExecParam

```csharp
nint ExecParam { get; }
```

#### Property Value

 [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

### <a id="STNCInterpreter_INCT_BlockExecObject_ExecType"></a> ExecType

```csharp
TNCExecObj ExecType { get; }
```

#### Property Value

 [TNCExecObj](STNCInterpreter.TNCExecObj.md)

### <a id="STNCInterpreter_INCT_BlockExecObject_IsOwn"></a> IsOwn

```csharp
bool IsOwn { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCInterpreter_INCT_BlockExecObject_IsUsed"></a> IsUsed

```csharp
bool IsUsed { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

