# <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer"></a> Interface ICamIpcRedundantAxesOptimizer

Namespace: [CAMIPC.TechOperation](CAMIPC.TechOperation.md)  
Assembly: CAMIPC.TechOperation.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("D5C3EA88-D024-4747-89FD-03A4C90D551E")]
public interface ICamIpcRedundantAxesOptimizer
```

## Properties

### <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer_AxisCount"></a> AxisCount

```csharp
int AxisCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer_CheckCollisions"></a> CheckCollisions

```csharp
bool CheckCollisions { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer_CheckJointLinks"></a> CheckJointLinks

```csharp
bool CheckJointLinks { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer_CheckPart"></a> CheckPart

```csharp
bool CheckPart { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer_CheckWorkpiece"></a> CheckWorkpiece

```csharp
bool CheckWorkpiece { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer_CurrentAxis"></a> CurrentAxis

```csharp
int CurrentAxis { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer_GraphPointCount"></a> GraphPointCount

```csharp
int GraphPointCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer_HasMap"></a> HasMap

```csharp
bool HasMap { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer_Resolution"></a> Resolution

```csharp
int Resolution { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer_SafeDistanceX"></a> SafeDistanceX

```csharp
double SafeDistanceX { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer_SafeDistanceY"></a> SafeDistanceY

```csharp
double SafeDistanceY { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer_Step"></a> Step

```csharp
double Step { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer_StepFromToolDiameter"></a> StepFromToolDiameter

```csharp
bool StepFromToolDiameter { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer_BuildGraph_CAMIPC_ExecuteContext_TExecuteContext__"></a> BuildGraph\(ref TExecuteContext\)

```csharp
void BuildGraph(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer_BuildMap_CAMIPC_ExecuteContext_TExecuteContext__"></a> BuildMap\(ref TExecuteContext\)

```csharp
void BuildMap(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer_GetAxisName_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAxisName\(int, ref TExecuteContext\)

```csharp
string GetAxisName(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer_GetGraphPoint_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetGraphPoint\(int, ref TExecuteContext\)

```csharp
TCamApiRedundantAxesGraphPoint GetGraphPoint(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TCamApiRedundantAxesGraphPoint](CAMAPI.TechOperation.TCamApiRedundantAxesGraphPoint.md)

### <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer_GetMapInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMapInfo\(ref TExecuteContext\)

```csharp
TCamApiRedundantAxesMapInfo GetMapInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TCamApiRedundantAxesMapInfo](CAMAPI.TechOperation.TCamApiRedundantAxesMapInfo.md)

### <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer_GetMapRow_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMapRow\(int, ref TExecuteContext\)

```csharp
TCamApiRedundantAxesMapRow GetMapRow(int Row, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TCamApiRedundantAxesMapRow](CAMAPI.TechOperation.TCamApiRedundantAxesMapRow.md)

### <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer_GetMapZone_System_Int32_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMapZone\(int, int, ref TExecuteContext\)

```csharp
TCamApiRedundantAxesMapZone GetMapZone(int Row, int Zone, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Zone` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TCamApiRedundantAxesMapZone](CAMAPI.TechOperation.TCamApiRedundantAxesMapZone.md)

### <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer_SelectAxis_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> SelectAxis\(int, ref TExecuteContext\)

```csharp
void SelectAxis(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_TechOperation_ICamIpcRedundantAxesOptimizer_UpdateToolpath_CAMIPC_ExecuteContext_TExecuteContext__"></a> UpdateToolpath\(ref TExecuteContext\)

```csharp
void UpdateToolpath(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

