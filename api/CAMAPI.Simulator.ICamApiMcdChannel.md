# <a id="CAMAPI_Simulator_ICamApiMcdChannel"></a> Interface ICamApiMcdChannel

Namespace: [CAMAPI.Simulator](CAMAPI.Simulator.md)  
Assembly: CAMAPI.Simulator.dll  

```csharp
[Guid("81431142-D7AB-4082-A9E7-F62F5D339D73")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiMcdChannel
```

## Properties

### <a id="CAMAPI_Simulator_ICamApiMcdChannel_CurrentMcdNode"></a> CurrentMcdNode

```csharp
ICamApiMcdNode CurrentMcdNode { get; set; }
```

#### Property Value

 [ICamApiMcdNode](CAMAPI.TechOperation.ICamApiMcdNode.md)

### <a id="CAMAPI_Simulator_ICamApiMcdChannel_CurrentOperation"></a> CurrentOperation

```csharp
ICamApiTechOperation CurrentOperation { get; set; }
```

#### Property Value

 [ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)

### <a id="CAMAPI_Simulator_ICamApiMcdChannel_Index"></a> Index

```csharp
int Index { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Simulator_ICamApiMcdChannel_MachineEvaluator"></a> MachineEvaluator

```csharp
ICamApiMachineEvaluator MachineEvaluator { get; }
```

#### Property Value

 [ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)

