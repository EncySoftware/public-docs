# <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonShapeThreadingModelItem"></a> Interface ICamIpcCommonShapeThreadingModelItem

Namespace: [CAMIPC.ModelFormerLatheTypes](CAMIPC.ModelFormerLatheTypes.md)  
Assembly: CAMIPC.ModelFormerLatheTypes.dll  

```csharp
[Guid("71DF50A8-98E5-40B9-BBFC-F9634C8BB547")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcCommonShapeThreadingModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonShapeThreadingModelItem_ActiveCycle"></a> ActiveCycle

```csharp
ICamIpcLatheCycle ActiveCycle { get; }
```

#### Property Value

 [ICamIpcLatheCycle](CAMIPC.ModelFormerLatheTypes.ICamIpcLatheCycle.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonShapeThreadingModelItem_ActiveCycleType"></a> ActiveCycleType

```csharp
TLatheShapeThreadCycleType ActiveCycleType { get; }
```

#### Property Value

 [TLatheShapeThreadCycleType](CAMAPI.ModelFormerLatheTypes.TLatheShapeThreadCycleType.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonShapeThreadingModelItem_Common"></a> Common

```csharp
ICamIpcLatheCycleCommon Common { get; }
```

#### Property Value

 [ICamIpcLatheCycleCommon](CAMIPC.ModelFormerLatheTypes.ICamIpcLatheCycleCommon.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonShapeThreadingModelItem_Leads"></a> Leads

```csharp
ICamIpcLatheCycleLeads Leads { get; }
```

#### Property Value

 [ICamIpcLatheCycleLeads](CAMIPC.ModelFormerLatheTypes.ICamIpcLatheCycleLeads.md)

## Methods

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonShapeThreadingModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcCommonShapeThreadingModelItem_SetActiveCycle_CAMAPI_ModelFormerLatheTypes_TLatheShapeThreadCycleType_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetActiveCycle\(TLatheShapeThreadCycleType, ref TExecuteContext\)

```csharp
void SetActiveCycle(TLatheShapeThreadCycleType CycleType, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CycleType` [TLatheShapeThreadCycleType](CAMAPI.ModelFormerLatheTypes.TLatheShapeThreadCycleType.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

