# <a id="CAMAPI_DotnetHelper_McdChannelHelper"></a> Class McdChannelHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMcdChannel](CAMAPI.Simulator.ICamApiMcdChannel.md)

```csharp
public static class McdChannelHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[McdChannelHelper](CAMAPI.DotnetHelper.McdChannelHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_McdChannelHelper_CurrentMcdNode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiMcdChannel__"></a> CurrentMcdNode\(ComWrapper<ICamApiMcdChannel\>\)

MCD node currently being processed by the simulator in this channel.

```csharp
public static ComWrapper<ICamApiMcdNode> CurrentMcdNode(this ComWrapper<ICamApiMcdChannel> channelCom)
```

#### Parameters

`channelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMcdChannel](CAMAPI.Simulator.ICamApiMcdChannel.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMcdNode](CAMAPI.TechOperation.ICamApiMcdNode.md)\>

### <a id="CAMAPI_DotnetHelper_McdChannelHelper_CurrentOperation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiMcdChannel__"></a> CurrentOperation\(ComWrapper<ICamApiMcdChannel\>\)

Operation currently being processed by the simulator in this channel.

```csharp
public static ComWrapper<ICamApiTechOperation> CurrentOperation(this ComWrapper<ICamApiMcdChannel> channelCom)
```

#### Parameters

`channelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMcdChannel](CAMAPI.Simulator.ICamApiMcdChannel.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

### <a id="CAMAPI_DotnetHelper_McdChannelHelper_Index_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiMcdChannel__"></a> Index\(ComWrapper<ICamApiMcdChannel\>\)

Zero-based index of the channel in the simulator.

```csharp
public static int Index(this ComWrapper<ICamApiMcdChannel> channelCom)
```

#### Parameters

`channelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMcdChannel](CAMAPI.Simulator.ICamApiMcdChannel.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_McdChannelHelper_MachineEvaluator_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiMcdChannel__"></a> MachineEvaluator\(ComWrapper<ICamApiMcdChannel\>\)

Live machine evaluator at the current simulation cursor of this channel.
Read the current tool control-point position in the workpiece (geometric)
coordinate system via <code>GetAbsoluteMatrix()</code> and in the world coordinate
system (WCS) via <code>GetCurrentWorkpieceCSWorldMatrix()</code>. Reflects the last
simulated frame — read it on a paused or stepped cursor.

```csharp
public static ComWrapper<ICamApiMachineEvaluator> MachineEvaluator(this ComWrapper<ICamApiMcdChannel> channelCom)
```

#### Parameters

`channelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMcdChannel](CAMAPI.Simulator.ICamApiMcdChannel.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

### <a id="CAMAPI_DotnetHelper_McdChannelHelper_SetCurrentMcdNode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiMcdChannel__CAMAPI_TechOperation_ICamApiMcdNode_"></a> SetCurrentMcdNode\(ComWrapper<ICamApiMcdChannel\>, ICamApiMcdNode\)

Move the simulation cursor in this channel to the given node.

```csharp
public static void SetCurrentMcdNode(this ComWrapper<ICamApiMcdChannel> channelCom, ICamApiMcdNode node)
```

#### Parameters

`channelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMcdChannel](CAMAPI.Simulator.ICamApiMcdChannel.md)\>

`node` [ICamApiMcdNode](CAMAPI.TechOperation.ICamApiMcdNode.md)

### <a id="CAMAPI_DotnetHelper_McdChannelHelper_SetCurrentOperation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiMcdChannel__CAMAPI_TechOperation_ICamApiTechOperation_"></a> SetCurrentOperation\(ComWrapper<ICamApiMcdChannel\>, ICamApiTechOperation\)

Activate the given operation in this channel.

```csharp
public static void SetCurrentOperation(this ComWrapper<ICamApiMcdChannel> channelCom, ICamApiTechOperation operation)
```

#### Parameters

`channelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMcdChannel](CAMAPI.Simulator.ICamApiMcdChannel.md)\>

`operation` [ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)

