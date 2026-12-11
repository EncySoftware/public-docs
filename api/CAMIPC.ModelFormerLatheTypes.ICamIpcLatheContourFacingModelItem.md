# <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheContourFacingModelItem"></a> Interface ICamIpcLatheContourFacingModelItem

Namespace: [CAMIPC.ModelFormerLatheTypes](CAMIPC.ModelFormerLatheTypes.md)  
Assembly: CAMIPC.ModelFormerLatheTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("720D4BB0-312B-4BAD-82C5-D4DBE86C17D7")]
public interface ICamIpcLatheContourFacingModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheContourFacingModelItem_ActiveCycle"></a> ActiveCycle

```csharp
ICamIpcLatheCycle ActiveCycle { get; }
```

#### Property Value

 [ICamIpcLatheCycle](CAMIPC.ModelFormerLatheTypes.ICamIpcLatheCycle.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheContourFacingModelItem_ActiveCycleType"></a> ActiveCycleType

```csharp
TLatheContourCycleType ActiveCycleType { get; }
```

#### Property Value

 [TLatheContourCycleType](CAMAPI.ModelFormerLatheTypes.TLatheContourCycleType.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheContourFacingModelItem_Common"></a> Common

```csharp
ICamIpcLatheCycleCommon Common { get; }
```

#### Property Value

 [ICamIpcLatheCycleCommon](CAMIPC.ModelFormerLatheTypes.ICamIpcLatheCycleCommon.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheContourFacingModelItem_Leads"></a> Leads

```csharp
ICamIpcLatheCycleLeads Leads { get; }
```

#### Property Value

 [ICamIpcLatheCycleLeads](CAMIPC.ModelFormerLatheTypes.ICamIpcLatheCycleLeads.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheContourFacingModelItem_OverrideFeeds"></a> OverrideFeeds

```csharp
ICamIpcLatheCycleOverrideFeeds OverrideFeeds { get; }
```

#### Property Value

 [ICamIpcLatheCycleOverrideFeeds](CAMIPC.ModelFormerLatheTypes.ICamIpcLatheCycleOverrideFeeds.md)

## Methods

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheContourFacingModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheContourFacingModelItem_SetActiveCycle_CAMAPI_ModelFormerLatheTypes_TLatheContourCycleType_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetActiveCycle\(TLatheContourCycleType, ref TExecuteContext\)

```csharp
void SetActiveCycle(TLatheContourCycleType CycleType, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CycleType` [TLatheContourCycleType](CAMAPI.ModelFormerLatheTypes.TLatheContourCycleType.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

