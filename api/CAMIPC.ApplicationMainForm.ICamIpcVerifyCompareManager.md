# <a id="CAMIPC_ApplicationMainForm_ICamIpcVerifyCompareManager"></a> Interface ICamIpcVerifyCompareManager

Namespace: [CAMIPC.ApplicationMainForm](CAMIPC.ApplicationMainForm.md)  
Assembly: CAMIPC.ApplicationMainForm.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("5637E067-683B-4AE5-AD3D-6B5696CF0584")]
public interface ICamIpcVerifyCompareManager
```

## Methods

### <a id="CAMIPC_ApplicationMainForm_ICamIpcVerifyCompareManager_GetEnabled_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetEnabled\(ref TExecuteContext\)

```csharp
bool GetEnabled(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcVerifyCompareManager_GetMeasureEnabled_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMeasureEnabled\(ref TExecuteContext\)

```csharp
bool GetMeasureEnabled(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcVerifyCompareManager_GetScale_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetScale\(ref TExecuteContext\)

```csharp
TCamApiVerifyCompareCompareScale GetScale(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TCamApiVerifyCompareCompareScale](CAMAPI.ApplicationMainForm.TCamApiVerifyCompareCompareScale.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcVerifyCompareManager_GetTolerance_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetTolerance\(ref TExecuteContext\)

```csharp
double GetTolerance(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcVerifyCompareManager_SetEnabled_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetEnabled\(bool, ref TExecuteContext\)

```csharp
void SetEnabled(bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcVerifyCompareManager_SetMeasureEnabled_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetMeasureEnabled\(bool, ref TExecuteContext\)

```csharp
void SetMeasureEnabled(bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcVerifyCompareManager_SetScale_CAMAPI_ApplicationMainForm_TCamApiVerifyCompareCompareScale_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetScale\(TCamApiVerifyCompareCompareScale, ref TExecuteContext\)

```csharp
void SetScale(TCamApiVerifyCompareCompareScale Scale, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Scale` [TCamApiVerifyCompareCompareScale](CAMAPI.ApplicationMainForm.TCamApiVerifyCompareCompareScale.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcVerifyCompareManager_SetTolerance_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetTolerance\(double, ref TExecuteContext\)

```csharp
void SetTolerance(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

