# <a id="CAMIPC_DotnetHelper_McdChannelHelper"></a> Class McdChannelHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcMcdChannel](CAMIPC.Simulator.ICamIpcMcdChannel.md)

```csharp
public static class McdChannelHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[McdChannelHelper](CAMIPC.DotnetHelper.McdChannelHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_McdChannelHelper_CurrentMcdNode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcMcdChannel__"></a> CurrentMcdNode\(ComWrapper<ICamIpcMcdChannel\>\)

MCD node currently being processed by the simulator in this channel.

```csharp
public static ComWrapper<ICamIpcMcdNode> CurrentMcdNode(this ComWrapper<ICamIpcMcdChannel> channelCom)
```

#### Parameters

`channelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMcdChannel](CAMIPC.Simulator.ICamIpcMcdChannel.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMcdNode](CAMIPC.TechOperation.ICamIpcMcdNode.md)\>

### <a id="CAMIPC_DotnetHelper_McdChannelHelper_CurrentOperation_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcMcdChannel__"></a> CurrentOperation\(ComWrapper<ICamIpcMcdChannel\>\)

Operation currently being processed by the simulator in this channel.

```csharp
public static ComWrapper<ICamIpcTechOperation> CurrentOperation(this ComWrapper<ICamIpcMcdChannel> channelCom)
```

#### Parameters

`channelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMcdChannel](CAMIPC.Simulator.ICamIpcMcdChannel.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

### <a id="CAMIPC_DotnetHelper_McdChannelHelper_Index_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcMcdChannel__"></a> Index\(ComWrapper<ICamIpcMcdChannel\>\)

Zero-based index of the channel in the simulator.

```csharp
public static int Index(this ComWrapper<ICamIpcMcdChannel> channelCom)
```

#### Parameters

`channelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMcdChannel](CAMIPC.Simulator.ICamIpcMcdChannel.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_McdChannelHelper_MachineEvaluator_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcMcdChannel__"></a> MachineEvaluator\(ComWrapper<ICamIpcMcdChannel\>\)

Live machine evaluator at the current simulation cursor of this channel.
Read the current tool control-point position in the workpiece (geometric)
coordinate system via <code>AbsoluteMatrix()</code> and in the world coordinate
system (WCS) via <code>CurrentWorkpieceCSWorldMatrix()</code>. Reflects the last
simulated frame — read it on a paused or stepped cursor.

```csharp
public static ComWrapper<ICamIpcMachineEvaluator> MachineEvaluator(this ComWrapper<ICamIpcMcdChannel> channelCom)
```

#### Parameters

`channelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMcdChannel](CAMIPC.Simulator.ICamIpcMcdChannel.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

### <a id="CAMIPC_DotnetHelper_McdChannelHelper_SetCurrentMcdNode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcMcdChannel__CAMIPC_TechOperation_ICamIpcMcdNode_"></a> SetCurrentMcdNode\(ComWrapper<ICamIpcMcdChannel\>, ICamIpcMcdNode\)

Move the simulation cursor in this channel to the given node and redraw the scene.

```csharp
public static void SetCurrentMcdNode(this ComWrapper<ICamIpcMcdChannel> channelCom, ICamIpcMcdNode node)
```

#### Parameters

`channelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMcdChannel](CAMIPC.Simulator.ICamIpcMcdChannel.md)\>

`node` [ICamIpcMcdNode](CAMIPC.TechOperation.ICamIpcMcdNode.md)

### <a id="CAMIPC_DotnetHelper_McdChannelHelper_SetCurrentOperation_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcMcdChannel__CAMIPC_TechOperation_ICamIpcTechOperation_"></a> SetCurrentOperation\(ComWrapper<ICamIpcMcdChannel\>, ICamIpcTechOperation\)

Activate the given operation in this channel (the simulator redraws the scene).

```csharp
public static void SetCurrentOperation(this ComWrapper<ICamIpcMcdChannel> channelCom, ICamIpcTechOperation operation)
```

#### Parameters

`channelCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMcdChannel](CAMIPC.Simulator.ICamIpcMcdChannel.md)\>

`operation` [ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)

