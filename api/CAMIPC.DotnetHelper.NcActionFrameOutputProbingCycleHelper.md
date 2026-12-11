# <a id="CAMIPC_DotnetHelper_NcActionFrameOutputProbingCycleHelper"></a> Class NcActionFrameOutputProbingCycleHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcNcActionProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcNcActionProbingCycle.md) and
[ICamIpcFrameOutputProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcFrameOutputProbingCycle.md).

```csharp
public static class NcActionFrameOutputProbingCycleHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[NcActionFrameOutputProbingCycleHelper](CAMIPC.DotnetHelper.NcActionFrameOutputProbingCycleHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_NcActionFrameOutputProbingCycleHelper_GetFrameOutputFormat_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFrameOutputProbingCycle__"></a> GetFrameOutputFormat\(ComWrapper<ICamIpcFrameOutputProbingCycle\>\)

Output format for the frame data:
0 = Matrix, 1 = Quaternion, 2 = EulerXYZ.

```csharp
public static int GetFrameOutputFormat(this ComWrapper<ICamIpcFrameOutputProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFrameOutputProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcFrameOutputProbingCycle.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_NcActionFrameOutputProbingCycleHelper_GetOutputMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcNcActionProbingCycle__"></a> GetOutputMode\(ComWrapper<ICamIpcNcActionProbingCycle\>\)

Output mode: 0 = EXTCYCLE (output as external cycle call),
1 = INSERT (insert raw NC string directly).

```csharp
public static int GetOutputMode(this ComWrapper<ICamIpcNcActionProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNcActionProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcNcActionProbingCycle.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_NcActionFrameOutputProbingCycleHelper_GetParentFrame_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFrameOutputProbingCycle__"></a> GetParentFrame\(ComWrapper<ICamIpcFrameOutputProbingCycle\>\)

Parent coordinate frame as a 4×4 homogeneous matrix.
The target frame is expressed relative to this frame.

```csharp
public static TST3DMatrix GetParentFrame(this ComWrapper<ICamIpcFrameOutputProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFrameOutputProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcFrameOutputProbingCycle.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_NcActionFrameOutputProbingCycleHelper_GetStringToInsert_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcNcActionProbingCycle__"></a> GetStringToInsert\(ComWrapper<ICamIpcNcActionProbingCycle\>\)

The NC string to insert when OutputMode is INSERT.

```csharp
public static string GetStringToInsert(this ComWrapper<ICamIpcNcActionProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNcActionProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcNcActionProbingCycle.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_NcActionFrameOutputProbingCycleHelper_GetTargetFrame_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFrameOutputProbingCycle__"></a> GetTargetFrame\(ComWrapper<ICamIpcFrameOutputProbingCycle\>\)

Target coordinate frame as a 4×4 homogeneous matrix
(position + XYZ Euler rotation in degrees).

```csharp
public static TST3DMatrix GetTargetFrame(this ComWrapper<ICamIpcFrameOutputProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFrameOutputProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcFrameOutputProbingCycle.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_NcActionFrameOutputProbingCycleHelper_SetFrameOutputFormat_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFrameOutputProbingCycle__System_Int32_"></a> SetFrameOutputFormat\(ComWrapper<ICamIpcFrameOutputProbingCycle\>, int\)

```csharp
public static void SetFrameOutputFormat(this ComWrapper<ICamIpcFrameOutputProbingCycle> c, int v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFrameOutputProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcFrameOutputProbingCycle.md)\>

`v` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_NcActionFrameOutputProbingCycleHelper_SetOutputMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcNcActionProbingCycle__System_Int32_"></a> SetOutputMode\(ComWrapper<ICamIpcNcActionProbingCycle\>, int\)

```csharp
public static void SetOutputMode(this ComWrapper<ICamIpcNcActionProbingCycle> c, int v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNcActionProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcNcActionProbingCycle.md)\>

`v` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_NcActionFrameOutputProbingCycleHelper_SetParentFrame_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFrameOutputProbingCycle__STTypes_TST3DMatrix_"></a> SetParentFrame\(ComWrapper<ICamIpcFrameOutputProbingCycle\>, TST3DMatrix\)

```csharp
public static void SetParentFrame(this ComWrapper<ICamIpcFrameOutputProbingCycle> c, TST3DMatrix v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFrameOutputProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcFrameOutputProbingCycle.md)\>

`v` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_NcActionFrameOutputProbingCycleHelper_SetStringToInsert_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcNcActionProbingCycle__System_String_"></a> SetStringToInsert\(ComWrapper<ICamIpcNcActionProbingCycle\>, string\)

```csharp
public static void SetStringToInsert(this ComWrapper<ICamIpcNcActionProbingCycle> c, string v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNcActionProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcNcActionProbingCycle.md)\>

`v` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_NcActionFrameOutputProbingCycleHelper_SetTargetFrame_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFrameOutputProbingCycle__STTypes_TST3DMatrix_"></a> SetTargetFrame\(ComWrapper<ICamIpcFrameOutputProbingCycle\>, TST3DMatrix\)

```csharp
public static void SetTargetFrame(this ComWrapper<ICamIpcFrameOutputProbingCycle> c, TST3DMatrix v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFrameOutputProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcFrameOutputProbingCycle.md)\>

`v` [TST3DMatrix](STTypes.TST3DMatrix.md)

