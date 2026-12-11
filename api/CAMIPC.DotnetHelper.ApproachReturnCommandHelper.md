# <a id="CAMIPC_DotnetHelper_ApproachReturnCommandHelper"></a> Class ApproachReturnCommandHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcApproachReturnCommand](CAMIPC.TechOperation.ICamIpcApproachReturnCommand.md). Position type, axis mode and
axis kind are integers mirroring the CAMAPI enums TCamApiApproachReturnPositionType /
TCamApiApproachReturnAxisMode / TCamApiApproachReturnAxisKind.

```csharp
public static class ApproachReturnCommandHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ApproachReturnCommandHelper](CAMIPC.DotnetHelper.ApproachReturnCommandHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ApproachReturnCommandHelper_AxisCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcApproachReturnCommand__"></a> AxisCount\(ComWrapper<ICamIpcApproachReturnCommand\>\)

Number of controllable axes of the command.

```csharp
public static int AxisCount(this ComWrapper<ICamIpcApproachReturnCommand> commandCom)
```

#### Parameters

`commandCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApproachReturnCommand](CAMIPC.TechOperation.ICamIpcApproachReturnCommand.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ApproachReturnCommandHelper_GetAxisId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcApproachReturnCommand__System_Int32_"></a> GetAxisId\(ComWrapper<ICamIpcApproachReturnCommand\>, int\)

Address (name) of the axis at the given index.

```csharp
public static string GetAxisId(this ComWrapper<ICamIpcApproachReturnCommand> commandCom, int axisIndex)
```

#### Parameters

`commandCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApproachReturnCommand](CAMIPC.TechOperation.ICamIpcApproachReturnCommand.md)\>

`axisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ApproachReturnCommandHelper_GetAxisKind_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcApproachReturnCommand__System_Int32_"></a> GetAxisKind\(ComWrapper<ICamIpcApproachReturnCommand\>, int\)

Group of the axis at the given index.

```csharp
public static int GetAxisKind(this ComWrapper<ICamIpcApproachReturnCommand> commandCom, int axisIndex)
```

#### Parameters

`commandCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApproachReturnCommand](CAMIPC.TechOperation.ICamIpcApproachReturnCommand.md)\>

`axisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ApproachReturnCommandHelper_GetAxisMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcApproachReturnCommand__System_Int32_"></a> GetAxisMode\(ComWrapper<ICamIpcApproachReturnCommand\>, int\)

How the axis at the given index is defined (unset/value/auto).

```csharp
public static int GetAxisMode(this ComWrapper<ICamIpcApproachReturnCommand> commandCom, int axisIndex)
```

#### Parameters

`commandCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApproachReturnCommand](CAMIPC.TechOperation.ICamIpcApproachReturnCommand.md)\>

`axisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ApproachReturnCommandHelper_GetAxisValue_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcApproachReturnCommand__System_Int32_"></a> GetAxisValue\(ComWrapper<ICamIpcApproachReturnCommand\>, int\)

Manual value of the axis at the given index.

```csharp
public static double GetAxisValue(this ComWrapper<ICamIpcApproachReturnCommand> commandCom, int axisIndex)
```

#### Parameters

`commandCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApproachReturnCommand](CAMIPC.TechOperation.ICamIpcApproachReturnCommand.md)\>

`axisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ApproachReturnCommandHelper_GetPositionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcApproachReturnCommand__"></a> GetPositionType\(ComWrapper<ICamIpcApproachReturnCommand\>\)

Position type of the command.

```csharp
public static int GetPositionType(this ComWrapper<ICamIpcApproachReturnCommand> commandCom)
```

#### Parameters

`commandCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApproachReturnCommand](CAMIPC.TechOperation.ICamIpcApproachReturnCommand.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ApproachReturnCommandHelper_SetAxisAuto_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcApproachReturnCommand__System_Int32_"></a> SetAxisAuto\(ComWrapper<ICamIpcApproachReturnCommand\>, int\)

Set the axis at the given index to Auto.

```csharp
public static void SetAxisAuto(this ComWrapper<ICamIpcApproachReturnCommand> commandCom, int axisIndex)
```

#### Parameters

`commandCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApproachReturnCommand](CAMIPC.TechOperation.ICamIpcApproachReturnCommand.md)\>

`axisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ApproachReturnCommandHelper_SetAxisUnset_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcApproachReturnCommand__System_Int32_"></a> SetAxisUnset\(ComWrapper<ICamIpcApproachReturnCommand\>, int\)

Unset the axis at the given index (keep the value from the current machine state).

```csharp
public static void SetAxisUnset(this ComWrapper<ICamIpcApproachReturnCommand> commandCom, int axisIndex)
```

#### Parameters

`commandCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApproachReturnCommand](CAMIPC.TechOperation.ICamIpcApproachReturnCommand.md)\>

`axisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ApproachReturnCommandHelper_SetAxisValue_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcApproachReturnCommand__System_Int32_System_Double_"></a> SetAxisValue\(ComWrapper<ICamIpcApproachReturnCommand\>, int, double\)

Set the axis at the given index to a fixed manual value.

```csharp
public static void SetAxisValue(this ComWrapper<ICamIpcApproachReturnCommand> commandCom, int axisIndex, double value)
```

#### Parameters

`commandCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApproachReturnCommand](CAMIPC.TechOperation.ICamIpcApproachReturnCommand.md)\>

`axisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ApproachReturnCommandHelper_SetPositionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcApproachReturnCommand__System_Int32_"></a> SetPositionType\(ComWrapper<ICamIpcApproachReturnCommand\>, int\)

Set the position type of the command; changing it rebuilds the command's axis set.

```csharp
public static void SetPositionType(this ComWrapper<ICamIpcApproachReturnCommand> commandCom, int value)
```

#### Parameters

`commandCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApproachReturnCommand](CAMIPC.TechOperation.ICamIpcApproachReturnCommand.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

