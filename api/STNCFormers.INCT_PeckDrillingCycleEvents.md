# <a id="STNCFormers_INCT_PeckDrillingCycleEvents"></a> Interface INCT\_PeckDrillingCycleEvents

Namespace: [STNCFormers](STNCFormers.md)  
Assembly: STNCFormers.dll  

```csharp
[Guid("8DC29568-2087-4115-8B52-CD5E3EECE367")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface INCT_PeckDrillingCycleEvents
```

## Methods

### <a id="STNCFormers_INCT_PeckDrillingCycleEvents_OnCalcNextDepth_System_Double__"></a> OnCalcNextDepth\(ref double\)

```csharp
void OnCalcNextDepth(ref double Depth)
```

#### Parameters

`Depth` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_PeckDrillingCycleEvents_OnGetNextClearance_System_Int32_System_Double__"></a> OnGetNextClearance\(int, ref double\)

```csharp
void OnGetNextClearance(int Iteration, ref double Clearance)
```

#### Parameters

`Iteration` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Clearance` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_PeckDrillingCycleEvents_OnGetNextFullReturn_System_Int32_System_Boolean__"></a> OnGetNextFullReturn\(int, ref bool\)

```csharp
void OnGetNextFullReturn(int Iteration, ref bool FullReturn)
```

#### Parameters

`Iteration` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`FullReturn` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_PeckDrillingCycleEvents_OnGetNextRetraction_System_Int32_System_Double__"></a> OnGetNextRetraction\(int, ref double\)

```csharp
void OnGetNextRetraction(int Iteration, ref double Retraction)
```

#### Parameters

`Iteration` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Retraction` [double](https://learn.microsoft.com/dotnet/api/system.double)

