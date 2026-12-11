# <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonThreadingModelItem"></a> Interface ICamApiCommonThreadingModelItem

Namespace: [CAMAPI.ModelFormerLatheTypes](CAMAPI.ModelFormerLatheTypes.md)  
Assembly: CAMAPI.ModelFormerLatheTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("48940614-7E81-4676-8F67-0F6E6EA42CC2")]
public interface ICamApiCommonThreadingModelItem
```

## Properties

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonThreadingModelItem_ActiveCycle"></a> ActiveCycle

```csharp
object ActiveCycle { get; }
```

#### Property Value

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonThreadingModelItem_ActiveCycleType"></a> ActiveCycleType

```csharp
TLatheThreadCycleType ActiveCycleType { get; }
```

#### Property Value

 [TLatheThreadCycleType](CAMAPI.ModelFormerLatheTypes.TLatheThreadCycleType.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonThreadingModelItem_Common"></a> Common

```csharp
ICamApiLatheCycleCommon Common { get; }
```

#### Property Value

 [ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonThreadingModelItem_Leads"></a> Leads

```csharp
ICamApiLatheCycleLeads Leads { get; }
```

#### Property Value

 [ICamApiLatheCycleLeads](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleLeads.md)

## Methods

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonThreadingModelItem_SetActiveCycle_CAMAPI_ModelFormerLatheTypes_TLatheThreadCycleType_CAMAPI_ResultStatus_TResultStatus__"></a> SetActiveCycle\(TLatheThreadCycleType, out TResultStatus\)

```csharp
void SetActiveCycle(TLatheThreadCycleType CycleType, out TResultStatus ResultStatus)
```

#### Parameters

`CycleType` [TLatheThreadCycleType](CAMAPI.ModelFormerLatheTypes.TLatheThreadCycleType.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

