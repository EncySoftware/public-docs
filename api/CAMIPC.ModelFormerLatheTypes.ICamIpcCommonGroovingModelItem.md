# <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonGroovingModelItem"></a> Interface ICamIpcCommonGroovingModelItem

Namespace: [CAMIPC.ModelFormerLatheTypes](CAMIPC.ModelFormerLatheTypes.md)  
Assembly: CAMIPC.ModelFormerLatheTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("DF5936CC-15D3-4EB2-8A31-079C5E176DC5")]
public interface ICamIpcCommonGroovingModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonGroovingModelItem_ActiveCycle"></a> ActiveCycle

```csharp
ICamIpcLatheCycle ActiveCycle { get; }
```

#### Property Value

 [ICamIpcLatheCycle](CAMIPC.ModelFormerLatheTypes.ICamIpcLatheCycle.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonGroovingModelItem_ActiveCycleType"></a> ActiveCycleType

```csharp
TLatheGrooveCycleType ActiveCycleType { get; }
```

#### Property Value

 [TLatheGrooveCycleType](CAMAPI.ModelFormerLatheTypes.TLatheGrooveCycleType.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonGroovingModelItem_Common"></a> Common

```csharp
ICamIpcLatheCycleCommon Common { get; }
```

#### Property Value

 [ICamIpcLatheCycleCommon](CAMIPC.ModelFormerLatheTypes.ICamIpcLatheCycleCommon.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonGroovingModelItem_Leads"></a> Leads

```csharp
ICamIpcLatheCycleLeads Leads { get; }
```

#### Property Value

 [ICamIpcLatheCycleLeads](CAMIPC.ModelFormerLatheTypes.ICamIpcLatheCycleLeads.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonGroovingModelItem_OverrideFeeds"></a> OverrideFeeds

```csharp
ICamIpcLatheCycleOverrideFeeds OverrideFeeds { get; }
```

#### Property Value

 [ICamIpcLatheCycleOverrideFeeds](CAMIPC.ModelFormerLatheTypes.ICamIpcLatheCycleOverrideFeeds.md)

## Methods

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonGroovingModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonGroovingModelItem_SetActiveCycle_CAMAPI_ModelFormerLatheTypes_TLatheGrooveCycleType_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetActiveCycle\(TLatheGrooveCycleType, ref TExecuteContext\)

```csharp
void SetActiveCycle(TLatheGrooveCycleType CycleType, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CycleType` [TLatheGrooveCycleType](CAMAPI.ModelFormerLatheTypes.TLatheGrooveCycleType.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

