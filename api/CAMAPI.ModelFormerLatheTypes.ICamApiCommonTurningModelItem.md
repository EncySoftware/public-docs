# <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonTurningModelItem"></a> Interface ICamApiCommonTurningModelItem

Namespace: [CAMAPI.ModelFormerLatheTypes](CAMAPI.ModelFormerLatheTypes.md)  
Assembly: CAMAPI.ModelFormerLatheTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("E4F50617-2839-4A12-D3E4-F5061728901B")]
public interface ICamApiCommonTurningModelItem
```

## Properties

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonTurningModelItem_ActiveCycle"></a> ActiveCycle

```csharp
object ActiveCycle { get; }
```

#### Property Value

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonTurningModelItem_ActiveCycleType"></a> ActiveCycleType

```csharp
TLatheContourCycleType ActiveCycleType { get; }
```

#### Property Value

 [TLatheContourCycleType](CAMAPI.ModelFormerLatheTypes.TLatheContourCycleType.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonTurningModelItem_Common"></a> Common

```csharp
ICamApiLatheCycleCommon Common { get; }
```

#### Property Value

 [ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonTurningModelItem_Leads"></a> Leads

```csharp
ICamApiLatheCycleLeads Leads { get; }
```

#### Property Value

 [ICamApiLatheCycleLeads](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleLeads.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonTurningModelItem_OverrideFeeds"></a> OverrideFeeds

```csharp
ICamApiLatheCycleOverrideFeeds OverrideFeeds { get; }
```

#### Property Value

 [ICamApiLatheCycleOverrideFeeds](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleOverrideFeeds.md)

## Methods

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonTurningModelItem_SetActiveCycle_CAMAPI_ModelFormerLatheTypes_TLatheContourCycleType_CAMAPI_ResultStatus_TResultStatus__"></a> SetActiveCycle\(TLatheContourCycleType, out TResultStatus\)

```csharp
void SetActiveCycle(TLatheContourCycleType CycleType, out TResultStatus ResultStatus)
```

#### Parameters

`CycleType` [TLatheContourCycleType](CAMAPI.ModelFormerLatheTypes.TLatheContourCycleType.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

