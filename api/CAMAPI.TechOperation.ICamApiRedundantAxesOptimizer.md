# <a id="CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer"></a> Interface ICamApiRedundantAxesOptimizer

Namespace: [CAMAPI.TechOperation](CAMAPI.TechOperation.md)  
Assembly: CAMAPI.TechOperation.dll  

```csharp
[Guid("292B0628-EA2E-4E7E-A78A-CA2DB7F941A2")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiRedundantAxesOptimizer
```

## Properties

### <a id="CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer_AxisCount"></a> AxisCount

```csharp
int AxisCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer_CheckCollisions"></a> CheckCollisions

```csharp
bool CheckCollisions { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer_CheckJointLinks"></a> CheckJointLinks

```csharp
bool CheckJointLinks { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer_CheckPart"></a> CheckPart

```csharp
bool CheckPart { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer_CheckWorkpiece"></a> CheckWorkpiece

```csharp
bool CheckWorkpiece { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer_CurrentAxis"></a> CurrentAxis

```csharp
int CurrentAxis { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer_GraphPointCount"></a> GraphPointCount

```csharp
int GraphPointCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer_HasMap"></a> HasMap

```csharp
bool HasMap { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer_Resolution"></a> Resolution

```csharp
int Resolution { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer_SafeDistanceX"></a> SafeDistanceX

```csharp
double SafeDistanceX { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer_SafeDistanceY"></a> SafeDistanceY

```csharp
double SafeDistanceY { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer_Step"></a> Step

```csharp
double Step { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer_StepFromToolDiameter"></a> StepFromToolDiameter

```csharp
bool StepFromToolDiameter { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer_BuildGraph_CAMAPI_ResultStatus_TResultStatus__"></a> BuildGraph\(out TResultStatus\)

```csharp
void BuildGraph(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer_BuildMap_CAMAPI_ResultStatus_TResultStatus__"></a> BuildMap\(out TResultStatus\)

```csharp
void BuildMap(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer_GetAxisName_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetAxisName\(int, out TResultStatus\)

```csharp
string GetAxisName(int Index, out TResultStatus ResultStatus)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer_GetGraphPoint_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetGraphPoint\(int, out TResultStatus\)

```csharp
TCamApiRedundantAxesGraphPoint GetGraphPoint(int Index, out TResultStatus ResultStatus)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TCamApiRedundantAxesGraphPoint](CAMAPI.TechOperation.TCamApiRedundantAxesGraphPoint.md)

### <a id="CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer_GetMapInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetMapInfo\(out TResultStatus\)

```csharp
TCamApiRedundantAxesMapInfo GetMapInfo(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TCamApiRedundantAxesMapInfo](CAMAPI.TechOperation.TCamApiRedundantAxesMapInfo.md)

### <a id="CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer_GetMapRow_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetMapRow\(int, out TResultStatus\)

```csharp
TCamApiRedundantAxesMapRow GetMapRow(int Row, out TResultStatus ResultStatus)
```

#### Parameters

`Row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TCamApiRedundantAxesMapRow](CAMAPI.TechOperation.TCamApiRedundantAxesMapRow.md)

### <a id="CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer_GetMapZone_System_Int32_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetMapZone\(int, int, out TResultStatus\)

```csharp
TCamApiRedundantAxesMapZone GetMapZone(int Row, int Zone, out TResultStatus ResultStatus)
```

#### Parameters

`Row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Zone` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TCamApiRedundantAxesMapZone](CAMAPI.TechOperation.TCamApiRedundantAxesMapZone.md)

### <a id="CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer_SelectAxis_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> SelectAxis\(int, out TResultStatus\)

```csharp
void SelectAxis(int Index, out TResultStatus ResultStatus)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiRedundantAxesOptimizer_UpdateToolpath_CAMAPI_ResultStatus_TResultStatus__"></a> UpdateToolpath\(out TResultStatus\)

```csharp
void UpdateToolpath(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

