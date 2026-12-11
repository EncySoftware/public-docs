# <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheContourFacingModelItem"></a> Interface ICamApiLatheContourFacingModelItem

Namespace: [CAMAPI.ModelFormerLatheTypes](CAMAPI.ModelFormerLatheTypes.md)  
Assembly: CAMAPI.ModelFormerLatheTypes.dll  

```csharp
[Guid("1C9E53CA-1257-4095-A5B7-A7154D2C95D8")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiLatheContourFacingModelItem
```

## Properties

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheContourFacingModelItem_ActiveCycle"></a> ActiveCycle

```csharp
object ActiveCycle { get; }
```

#### Property Value

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheContourFacingModelItem_ActiveCycleType"></a> ActiveCycleType

```csharp
TLatheContourCycleType ActiveCycleType { get; }
```

#### Property Value

 [TLatheContourCycleType](CAMAPI.ModelFormerLatheTypes.TLatheContourCycleType.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheContourFacingModelItem_Common"></a> Common

```csharp
ICamApiLatheCycleCommon Common { get; }
```

#### Property Value

 [ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheContourFacingModelItem_Leads"></a> Leads

```csharp
ICamApiLatheCycleLeads Leads { get; }
```

#### Property Value

 [ICamApiLatheCycleLeads](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleLeads.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheContourFacingModelItem_OverrideFeeds"></a> OverrideFeeds

```csharp
ICamApiLatheCycleOverrideFeeds OverrideFeeds { get; }
```

#### Property Value

 [ICamApiLatheCycleOverrideFeeds](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleOverrideFeeds.md)

## Methods

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheContourFacingModelItem_SetActiveCycle_CAMAPI_ModelFormerLatheTypes_TLatheContourCycleType_CAMAPI_ResultStatus_TResultStatus__"></a> SetActiveCycle\(TLatheContourCycleType, out TResultStatus\)

```csharp
void SetActiveCycle(TLatheContourCycleType CycleType, out TResultStatus ResultStatus)
```

#### Parameters

`CycleType` [TLatheContourCycleType](CAMAPI.ModelFormerLatheTypes.TLatheContourCycleType.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

