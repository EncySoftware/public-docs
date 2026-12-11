# <a id="CAMAPI_ModelFormerTypes_ICamApiFrameOutputProbingCycle"></a> Interface ICamApiFrameOutputProbingCycle

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("8D84FBF2-E5A7-41FE-9086-FDF36992633B")]
public interface ICamApiFrameOutputProbingCycle
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiFrameOutputProbingCycle_FrameOutputFormat"></a> FrameOutputFormat

```csharp
int FrameOutputFormat { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFrameOutputProbingCycle_ParentFrame"></a> ParentFrame

```csharp
TST3DMatrix ParentFrame { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiFrameOutputProbingCycle_TargetFrame"></a> TargetFrame

```csharp
TST3DMatrix TargetFrame { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

