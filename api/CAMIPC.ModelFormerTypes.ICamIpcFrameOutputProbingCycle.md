# <a id="CAMIPC_ModelFormerTypes_ICamIpcFrameOutputProbingCycle"></a> Interface ICamIpcFrameOutputProbingCycle

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("410298D8-BF66-4EB5-9269-FA8AFE82895F")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcFrameOutputProbingCycle
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFrameOutputProbingCycle_FrameOutputFormat"></a> FrameOutputFormat

```csharp
int FrameOutputFormat { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFrameOutputProbingCycle_ParentFrame"></a> ParentFrame

```csharp
TST3DMatrix ParentFrame { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFrameOutputProbingCycle_TargetFrame"></a> TargetFrame

```csharp
TST3DMatrix TargetFrame { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcFrameOutputProbingCycle_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

