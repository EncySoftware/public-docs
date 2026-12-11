# <a id="CAMIPC_ApplicationMainForm_ICamIpcFiltersManager"></a> Interface ICamIpcFiltersManager

Namespace: [CAMIPC.ApplicationMainForm](CAMIPC.ApplicationMainForm.md)  
Assembly: CAMIPC.ApplicationMainForm.dll  

```csharp
[Guid("0487F03E-9B77-428B-B4B4-71DF6F2ACAEF")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcFiltersManager
```

## Methods

### <a id="CAMIPC_ApplicationMainForm_ICamIpcFiltersManager_GetFilterEnabled_CAMAPI_ApplicationMainForm_TWorkFilterType_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFilterEnabled\(TWorkFilterType, ref TExecuteContext\)

```csharp
bool GetFilterEnabled(TWorkFilterType FilterType, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FilterType` [TWorkFilterType](CAMAPI.ApplicationMainForm.TWorkFilterType.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcFiltersManager_SetFilterEnabled_CAMAPI_ApplicationMainForm_TWorkFilterType_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetFilterEnabled\(TWorkFilterType, bool, ref TExecuteContext\)

```csharp
void SetFilterEnabled(TWorkFilterType FilterType, bool IsEnabled, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FilterType` [TWorkFilterType](CAMAPI.ApplicationMainForm.TWorkFilterType.md)

`IsEnabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

