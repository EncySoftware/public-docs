# <a id="CAMIPC_TechOperation_ICamIpcApproachReturnCommand"></a> Interface ICamIpcApproachReturnCommand

Namespace: [CAMIPC.TechOperation](CAMIPC.TechOperation.md)  
Assembly: CAMIPC.TechOperation.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("1B9C7E50-6A2D-4F83-9E41-5C0D8A7B2F16")]
public interface ICamIpcApproachReturnCommand
```

## Methods

### <a id="CAMIPC_TechOperation_ICamIpcApproachReturnCommand_GetAxisCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAxisCount\(ref TExecuteContext\)

```csharp
int GetAxisCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_TechOperation_ICamIpcApproachReturnCommand_GetAxisId_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAxisId\(int, ref TExecuteContext\)

```csharp
string GetAxisId(int AxisIndex, ref TExecuteContext ExecuteContext)
```

#### Parameters

`AxisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_TechOperation_ICamIpcApproachReturnCommand_GetAxisKind_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAxisKind\(int, ref TExecuteContext\)

```csharp
int GetAxisKind(int AxisIndex, ref TExecuteContext ExecuteContext)
```

#### Parameters

`AxisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_TechOperation_ICamIpcApproachReturnCommand_GetAxisMode_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAxisMode\(int, ref TExecuteContext\)

```csharp
int GetAxisMode(int AxisIndex, ref TExecuteContext ExecuteContext)
```

#### Parameters

`AxisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_TechOperation_ICamIpcApproachReturnCommand_GetAxisValue_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAxisValue\(int, ref TExecuteContext\)

```csharp
double GetAxisValue(int AxisIndex, ref TExecuteContext ExecuteContext)
```

#### Parameters

`AxisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_TechOperation_ICamIpcApproachReturnCommand_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_TechOperation_ICamIpcApproachReturnCommand_GetPositionType_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPositionType\(ref TExecuteContext\)

```csharp
int GetPositionType(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_TechOperation_ICamIpcApproachReturnCommand_SetAxisAuto_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetAxisAuto\(int, ref TExecuteContext\)

```csharp
void SetAxisAuto(int AxisIndex, ref TExecuteContext ExecuteContext)
```

#### Parameters

`AxisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_TechOperation_ICamIpcApproachReturnCommand_SetAxisUnset_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetAxisUnset\(int, ref TExecuteContext\)

```csharp
void SetAxisUnset(int AxisIndex, ref TExecuteContext ExecuteContext)
```

#### Parameters

`AxisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_TechOperation_ICamIpcApproachReturnCommand_SetAxisValue_System_Int32_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetAxisValue\(int, double, ref TExecuteContext\)

```csharp
void SetAxisValue(int AxisIndex, double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`AxisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_TechOperation_ICamIpcApproachReturnCommand_SetPositionType_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetPositionType\(int, ref TExecuteContext\)

```csharp
void SetPositionType(int Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

