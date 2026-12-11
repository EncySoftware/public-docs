# <a id="CAMAPI_TechOperation_ICamApiApproachReturnRule"></a> Interface ICamApiApproachReturnRule

Namespace: [CAMAPI.TechOperation](CAMAPI.TechOperation.md)  
Assembly: CAMAPI.TechOperation.dll  

```csharp
[Guid("C8F5D2B3-A04E-4F7B-9D26-3B8A7E0F1C45")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiApproachReturnRule
```

## Methods

### <a id="CAMAPI_TechOperation_ICamApiApproachReturnRule_AddCommand_CAMAPI_TechOperation_TCamApiApproachReturnPositionType_CAMAPI_ResultStatus_TResultStatus__"></a> AddCommand\(TCamApiApproachReturnPositionType, out TResultStatus\)

```csharp
ICamApiApproachReturnCommand AddCommand(TCamApiApproachReturnPositionType PositionType, out TResultStatus ResultStatus)
```

#### Parameters

`PositionType` [TCamApiApproachReturnPositionType](CAMAPI.TechOperation.TCamApiApproachReturnPositionType.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiApproachReturnCommand](CAMAPI.TechOperation.ICamApiApproachReturnCommand.md)

### <a id="CAMAPI_TechOperation_ICamApiApproachReturnRule_Clear_CAMAPI_ResultStatus_TResultStatus__"></a> Clear\(out TResultStatus\)

```csharp
void Clear(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiApproachReturnRule_DeleteCommand_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> DeleteCommand\(int, out TResultStatus\)

```csharp
void DeleteCommand(int Index, out TResultStatus ResultStatus)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiApproachReturnRule_GetCommand_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetCommand\(int, out TResultStatus\)

```csharp
ICamApiApproachReturnCommand GetCommand(int Index, out TResultStatus ResultStatus)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiApproachReturnCommand](CAMAPI.TechOperation.ICamApiApproachReturnCommand.md)

### <a id="CAMAPI_TechOperation_ICamApiApproachReturnRule_GetCommandCount_CAMAPI_ResultStatus_TResultStatus__"></a> GetCommandCount\(out TResultStatus\)

```csharp
int GetCommandCount(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

