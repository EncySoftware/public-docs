# <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonTurningModelItem"></a> Interface ICamIpcCommonTurningModelItem

Namespace: [CAMIPC.ModelFormerLatheTypes](CAMIPC.ModelFormerLatheTypes.md)  
Assembly: CAMIPC.ModelFormerLatheTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("9B00A076-7951-47A7-B420-81B65D882E28")]
public interface ICamIpcCommonTurningModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonTurningModelItem_ActiveCycle"></a> ActiveCycle

```csharp
ICamIpcLatheCycle ActiveCycle { get; }
```

#### Property Value

 [ICamIpcLatheCycle](CAMIPC.ModelFormerLatheTypes.ICamIpcLatheCycle.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonTurningModelItem_ActiveCycleType"></a> ActiveCycleType

```csharp
TLatheContourCycleType ActiveCycleType { get; }
```

#### Property Value

 [TLatheContourCycleType](CAMAPI.ModelFormerLatheTypes.TLatheContourCycleType.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonTurningModelItem_Common"></a> Common

```csharp
ICamIpcLatheCycleCommon Common { get; }
```

#### Property Value

 [ICamIpcLatheCycleCommon](CAMIPC.ModelFormerLatheTypes.ICamIpcLatheCycleCommon.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonTurningModelItem_Leads"></a> Leads

```csharp
ICamIpcLatheCycleLeads Leads { get; }
```

#### Property Value

 [ICamIpcLatheCycleLeads](CAMIPC.ModelFormerLatheTypes.ICamIpcLatheCycleLeads.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonTurningModelItem_OverrideFeeds"></a> OverrideFeeds

```csharp
ICamIpcLatheCycleOverrideFeeds OverrideFeeds { get; }
```

#### Property Value

 [ICamIpcLatheCycleOverrideFeeds](CAMIPC.ModelFormerLatheTypes.ICamIpcLatheCycleOverrideFeeds.md)

## Methods

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonTurningModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonTurningModelItem_SetActiveCycle_CAMAPI_ModelFormerLatheTypes_TLatheContourCycleType_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetActiveCycle\(TLatheContourCycleType, ref TExecuteContext\)

```csharp
void SetActiveCycle(TLatheContourCycleType CycleType, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CycleType` [TLatheContourCycleType](CAMAPI.ModelFormerLatheTypes.TLatheContourCycleType.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

