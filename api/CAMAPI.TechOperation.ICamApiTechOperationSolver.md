# <a id="CAMAPI_TechOperation_ICamApiTechOperationSolver"></a> Interface ICamApiTechOperationSolver

Namespace: [CAMAPI.TechOperation](CAMAPI.TechOperation.md)  
Assembly: CAMAPI.TechOperation.dll  

```csharp
[Guid("4559EFD1-F631-451F-B5E7-D6F6A66F7ACB")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiTechOperationSolver
```

## Methods

### <a id="CAMAPI_TechOperation_ICamApiTechOperationSolver_FinalizeSolver"></a> FinalizeSolver\(\)

```csharp
void FinalizeSolver()
```

### <a id="CAMAPI_TechOperation_ICamApiTechOperationSolver_GetPropIterator_System_String_STCustomPropTypes_IST_CustomPropIterator__CAMAPI_ResultStatus_TResultStatus__"></a> GetPropIterator\(string, out IST\_CustomPropIterator, out TResultStatus\)

```csharp
bool GetPropIterator(string PageID, out IST_CustomPropIterator iterator, out TResultStatus ResultStatus)
```

#### Parameters

`PageID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`iterator` [IST\_CustomPropIterator](STCustomPropTypes.IST_CustomPropIterator.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperationSolver_InitSolver_CAMAPI_TechOperation_ICamApiTechOperationSolverInitializeContext_CAMAPI_ResultStatus_TResultStatus__"></a> InitSolver\(ICamApiTechOperationSolverInitializeContext, out TResultStatus\)

```csharp
void InitSolver(ICamApiTechOperationSolverInitializeContext Context, out TResultStatus ResultStatus)
```

#### Parameters

`Context` [ICamApiTechOperationSolverInitializeContext](CAMAPI.TechOperation.ICamApiTechOperationSolverInitializeContext.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperationSolver_MakeWorkPath_CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_CAMAPI_TechOperation_ICamApiTechOperation_CAMAPI_ResultStatus_TResultStatus__"></a> MakeWorkPath\(ICamApiCLDReceiver, ICamApiTechOperation, out TResultStatus\)

```csharp
void MakeWorkPath(ICamApiCLDReceiver cldFormer, ICamApiTechOperation TechOperation, out TResultStatus ResultStatus)
```

#### Parameters

`cldFormer` [ICamApiCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiCLDReceiver.md)

`TechOperation` [ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperationSolver_OnPropFilterChanged_System_String_System_String_"></a> OnPropFilterChanged\(string, string\)

```csharp
void OnPropFilterChanged(string ParameterName, string Value)
```

#### Parameters

`ParameterName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

