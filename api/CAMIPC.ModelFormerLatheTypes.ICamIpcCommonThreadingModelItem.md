# <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonThreadingModelItem"></a> Interface ICamIpcCommonThreadingModelItem

Namespace: [CAMIPC.ModelFormerLatheTypes](CAMIPC.ModelFormerLatheTypes.md)  
Assembly: CAMIPC.ModelFormerLatheTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("5E22E5B0-98AF-4CE7-ABBD-F1E5C350568E")]
public interface ICamIpcCommonThreadingModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonThreadingModelItem_ActiveCycle"></a> ActiveCycle

```csharp
ICamIpcLatheCycle ActiveCycle { get; }
```

#### Property Value

 [ICamIpcLatheCycle](CAMIPC.ModelFormerLatheTypes.ICamIpcLatheCycle.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonThreadingModelItem_ActiveCycleType"></a> ActiveCycleType

```csharp
TLatheThreadCycleType ActiveCycleType { get; }
```

#### Property Value

 [TLatheThreadCycleType](CAMAPI.ModelFormerLatheTypes.TLatheThreadCycleType.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonThreadingModelItem_Common"></a> Common

```csharp
ICamIpcLatheCycleCommon Common { get; }
```

#### Property Value

 [ICamIpcLatheCycleCommon](CAMIPC.ModelFormerLatheTypes.ICamIpcLatheCycleCommon.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonThreadingModelItem_Leads"></a> Leads

```csharp
ICamIpcLatheCycleLeads Leads { get; }
```

#### Property Value

 [ICamIpcLatheCycleLeads](CAMIPC.ModelFormerLatheTypes.ICamIpcLatheCycleLeads.md)

## Methods

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonThreadingModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonThreadingModelItem_SetActiveCycle_CAMAPI_ModelFormerLatheTypes_TLatheThreadCycleType_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetActiveCycle\(TLatheThreadCycleType, ref TExecuteContext\)

```csharp
void SetActiveCycle(TLatheThreadCycleType CycleType, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CycleType` [TLatheThreadCycleType](CAMAPI.ModelFormerLatheTypes.TLatheThreadCycleType.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

