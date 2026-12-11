# <a id="CAMAPI_DotnetHelper_NcActionFrameOutputProbingCycleHelper"></a> Class NcActionFrameOutputProbingCycleHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiNcActionProbingCycle](CAMAPI.ModelFormerTypes.ICamApiNcActionProbingCycle.md) and
[ICamApiFrameOutputProbingCycle](CAMAPI.ModelFormerTypes.ICamApiFrameOutputProbingCycle.md).

```csharp
public static class NcActionFrameOutputProbingCycleHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[NcActionFrameOutputProbingCycleHelper](CAMAPI.DotnetHelper.NcActionFrameOutputProbingCycleHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_NcActionFrameOutputProbingCycleHelper_GetFrameOutputFormat_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFrameOutputProbingCycle__"></a> GetFrameOutputFormat\(ComWrapper<ICamApiFrameOutputProbingCycle\>\)

Output format for the frame data:
0 = Matrix, 1 = Quaternion, 2 = EulerXYZ.

```csharp
public static int GetFrameOutputFormat(this ComWrapper<ICamApiFrameOutputProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFrameOutputProbingCycle](CAMAPI.ModelFormerTypes.ICamApiFrameOutputProbingCycle.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_NcActionFrameOutputProbingCycleHelper_GetOutputMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiNcActionProbingCycle__"></a> GetOutputMode\(ComWrapper<ICamApiNcActionProbingCycle\>\)

Output mode: 0 = EXTCYCLE (output as external cycle call),
1 = INSERT (insert raw NC string directly).

```csharp
public static int GetOutputMode(this ComWrapper<ICamApiNcActionProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNcActionProbingCycle](CAMAPI.ModelFormerTypes.ICamApiNcActionProbingCycle.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_NcActionFrameOutputProbingCycleHelper_GetParentFrame_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFrameOutputProbingCycle__"></a> GetParentFrame\(ComWrapper<ICamApiFrameOutputProbingCycle\>\)

Parent coordinate frame as a 4×4 homogeneous matrix.
The target frame is expressed relative to this frame.

```csharp
public static TST3DMatrix GetParentFrame(this ComWrapper<ICamApiFrameOutputProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFrameOutputProbingCycle](CAMAPI.ModelFormerTypes.ICamApiFrameOutputProbingCycle.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_NcActionFrameOutputProbingCycleHelper_GetStringToInsert_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiNcActionProbingCycle__"></a> GetStringToInsert\(ComWrapper<ICamApiNcActionProbingCycle\>\)

The NC string to insert when OutputMode is INSERT.

```csharp
public static string GetStringToInsert(this ComWrapper<ICamApiNcActionProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNcActionProbingCycle](CAMAPI.ModelFormerTypes.ICamApiNcActionProbingCycle.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_NcActionFrameOutputProbingCycleHelper_GetTargetFrame_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFrameOutputProbingCycle__"></a> GetTargetFrame\(ComWrapper<ICamApiFrameOutputProbingCycle\>\)

Target coordinate frame as a 4×4 homogeneous matrix
(position + XYZ Euler rotation in degrees).

```csharp
public static TST3DMatrix GetTargetFrame(this ComWrapper<ICamApiFrameOutputProbingCycle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFrameOutputProbingCycle](CAMAPI.ModelFormerTypes.ICamApiFrameOutputProbingCycle.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_NcActionFrameOutputProbingCycleHelper_SetFrameOutputFormat_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFrameOutputProbingCycle__System_Int32_"></a> SetFrameOutputFormat\(ComWrapper<ICamApiFrameOutputProbingCycle\>, int\)

```csharp
public static void SetFrameOutputFormat(this ComWrapper<ICamApiFrameOutputProbingCycle> c, int v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFrameOutputProbingCycle](CAMAPI.ModelFormerTypes.ICamApiFrameOutputProbingCycle.md)\>

`v` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_NcActionFrameOutputProbingCycleHelper_SetOutputMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiNcActionProbingCycle__System_Int32_"></a> SetOutputMode\(ComWrapper<ICamApiNcActionProbingCycle\>, int\)

```csharp
public static void SetOutputMode(this ComWrapper<ICamApiNcActionProbingCycle> c, int v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNcActionProbingCycle](CAMAPI.ModelFormerTypes.ICamApiNcActionProbingCycle.md)\>

`v` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_NcActionFrameOutputProbingCycleHelper_SetParentFrame_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFrameOutputProbingCycle__STTypes_TST3DMatrix_"></a> SetParentFrame\(ComWrapper<ICamApiFrameOutputProbingCycle\>, TST3DMatrix\)

```csharp
public static void SetParentFrame(this ComWrapper<ICamApiFrameOutputProbingCycle> c, TST3DMatrix v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFrameOutputProbingCycle](CAMAPI.ModelFormerTypes.ICamApiFrameOutputProbingCycle.md)\>

`v` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_NcActionFrameOutputProbingCycleHelper_SetStringToInsert_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiNcActionProbingCycle__System_String_"></a> SetStringToInsert\(ComWrapper<ICamApiNcActionProbingCycle\>, string\)

```csharp
public static void SetStringToInsert(this ComWrapper<ICamApiNcActionProbingCycle> c, string v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNcActionProbingCycle](CAMAPI.ModelFormerTypes.ICamApiNcActionProbingCycle.md)\>

`v` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_NcActionFrameOutputProbingCycleHelper_SetTargetFrame_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFrameOutputProbingCycle__STTypes_TST3DMatrix_"></a> SetTargetFrame\(ComWrapper<ICamApiFrameOutputProbingCycle\>, TST3DMatrix\)

```csharp
public static void SetTargetFrame(this ComWrapper<ICamApiFrameOutputProbingCycle> c, TST3DMatrix v)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFrameOutputProbingCycle](CAMAPI.ModelFormerTypes.ICamApiFrameOutputProbingCycle.md)\>

`v` [TST3DMatrix](STTypes.TST3DMatrix.md)

