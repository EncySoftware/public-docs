# <a id="CAMAPI_TechOperation_ICamApiApproachReturnCommand"></a> Interface ICamApiApproachReturnCommand

Namespace: [CAMAPI.TechOperation](CAMAPI.TechOperation.md)  
Assembly: CAMAPI.TechOperation.dll  

```csharp
[Guid("B7E4C1A2-9F3D-4E6A-8C15-2A7F6D9E0B34")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiApproachReturnCommand
```

## Methods

### <a id="CAMAPI_TechOperation_ICamApiApproachReturnCommand_GetAxisCount_CAMAPI_ResultStatus_TResultStatus__"></a> GetAxisCount\(out TResultStatus\)

```csharp
int GetAxisCount(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_TechOperation_ICamApiApproachReturnCommand_GetAxisId_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetAxisId\(int, out TResultStatus\)

```csharp
string GetAxisId(int AxisIndex, out TResultStatus ResultStatus)
```

#### Parameters

`AxisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_TechOperation_ICamApiApproachReturnCommand_GetAxisKind_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetAxisKind\(int, out TResultStatus\)

```csharp
TCamApiApproachReturnAxisKind GetAxisKind(int AxisIndex, out TResultStatus ResultStatus)
```

#### Parameters

`AxisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TCamApiApproachReturnAxisKind](CAMAPI.TechOperation.TCamApiApproachReturnAxisKind.md)

### <a id="CAMAPI_TechOperation_ICamApiApproachReturnCommand_GetAxisMode_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetAxisMode\(int, out TResultStatus\)

```csharp
TCamApiApproachReturnAxisMode GetAxisMode(int AxisIndex, out TResultStatus ResultStatus)
```

#### Parameters

`AxisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TCamApiApproachReturnAxisMode](CAMAPI.TechOperation.TCamApiApproachReturnAxisMode.md)

### <a id="CAMAPI_TechOperation_ICamApiApproachReturnCommand_GetAxisValue_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetAxisValue\(int, out TResultStatus\)

```csharp
double GetAxisValue(int AxisIndex, out TResultStatus ResultStatus)
```

#### Parameters

`AxisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_TechOperation_ICamApiApproachReturnCommand_GetPositionType_CAMAPI_ResultStatus_TResultStatus__"></a> GetPositionType\(out TResultStatus\)

```csharp
TCamApiApproachReturnPositionType GetPositionType(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TCamApiApproachReturnPositionType](CAMAPI.TechOperation.TCamApiApproachReturnPositionType.md)

### <a id="CAMAPI_TechOperation_ICamApiApproachReturnCommand_SetAxisAuto_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> SetAxisAuto\(int, out TResultStatus\)

```csharp
void SetAxisAuto(int AxisIndex, out TResultStatus ResultStatus)
```

#### Parameters

`AxisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiApproachReturnCommand_SetAxisUnset_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> SetAxisUnset\(int, out TResultStatus\)

```csharp
void SetAxisUnset(int AxisIndex, out TResultStatus ResultStatus)
```

#### Parameters

`AxisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiApproachReturnCommand_SetAxisValue_System_Int32_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetAxisValue\(int, double, out TResultStatus\)

```csharp
void SetAxisValue(int AxisIndex, double Value, out TResultStatus ResultStatus)
```

#### Parameters

`AxisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiApproachReturnCommand_SetPositionType_CAMAPI_TechOperation_TCamApiApproachReturnPositionType_CAMAPI_ResultStatus_TResultStatus__"></a> SetPositionType\(TCamApiApproachReturnPositionType, out TResultStatus\)

```csharp
void SetPositionType(TCamApiApproachReturnPositionType Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [TCamApiApproachReturnPositionType](CAMAPI.TechOperation.TCamApiApproachReturnPositionType.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

