# <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGrooveBackOff"></a> Interface ICamIpcLatheCycleGrooveBackOff

Namespace: [CAMIPC.ModelFormerLatheTypes](CAMIPC.ModelFormerLatheTypes.md)  
Assembly: CAMIPC.ModelFormerLatheTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("F3165117-F49B-46CA-B43B-AD770BFE3A32")]
public interface ICamIpcLatheCycleGrooveBackOff
```

## Properties

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGrooveBackOff_BackOffType"></a> BackOffType

```csharp
TLatheGrooveBackOffType BackOffType { get; set; }
```

#### Property Value

 [TLatheGrooveBackOffType](CAMAPI.ModelFormerLatheTypes.TLatheGrooveBackOffType.md)

## Methods

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGrooveBackOff_GetBackOffIsDistance_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetBackOffIsDistance\(out double, ref TExecuteContext\)

```csharp
bool GetBackOffIsDistance(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGrooveBackOff_GetBackOffIsPercent_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetBackOffIsPercent\(out double, ref TExecuteContext\)

```csharp
bool GetBackOffIsPercent(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGrooveBackOff_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGrooveBackOff_SetBackOffIsDistance_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetBackOffIsDistance\(double, ref TExecuteContext\)

```csharp
void SetBackOffIsDistance(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleGrooveBackOff_SetBackOffIsPercent_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetBackOffIsPercent\(double, ref TExecuteContext\)

```csharp
void SetBackOffIsPercent(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

