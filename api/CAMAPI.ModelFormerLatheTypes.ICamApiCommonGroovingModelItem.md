# <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonGroovingModelItem"></a> Interface ICamApiCommonGroovingModelItem

Namespace: [CAMAPI.ModelFormerLatheTypes](CAMAPI.ModelFormerLatheTypes.md)  
Assembly: CAMAPI.ModelFormerLatheTypes.dll  

```csharp
[Guid("8804F325-4086-4CD4-9D55-6D1A407EDE0E")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiCommonGroovingModelItem
```

## Properties

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonGroovingModelItem_ActiveCycle"></a> ActiveCycle

```csharp
object ActiveCycle { get; }
```

#### Property Value

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonGroovingModelItem_ActiveCycleType"></a> ActiveCycleType

```csharp
TLatheGrooveCycleType ActiveCycleType { get; }
```

#### Property Value

 [TLatheGrooveCycleType](CAMAPI.ModelFormerLatheTypes.TLatheGrooveCycleType.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonGroovingModelItem_Common"></a> Common

```csharp
ICamApiLatheCycleCommon Common { get; }
```

#### Property Value

 [ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonGroovingModelItem_Leads"></a> Leads

```csharp
ICamApiLatheCycleLeads Leads { get; }
```

#### Property Value

 [ICamApiLatheCycleLeads](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleLeads.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonGroovingModelItem_OverrideFeeds"></a> OverrideFeeds

```csharp
ICamApiLatheCycleOverrideFeeds OverrideFeeds { get; }
```

#### Property Value

 [ICamApiLatheCycleOverrideFeeds](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleOverrideFeeds.md)

## Methods

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonGroovingModelItem_SetActiveCycle_CAMAPI_ModelFormerLatheTypes_TLatheGrooveCycleType_CAMAPI_ResultStatus_TResultStatus__"></a> SetActiveCycle\(TLatheGrooveCycleType, out TResultStatus\)

```csharp
void SetActiveCycle(TLatheGrooveCycleType CycleType, out TResultStatus ResultStatus)
```

#### Parameters

`CycleType` [TLatheGrooveCycleType](CAMAPI.ModelFormerLatheTypes.TLatheGrooveCycleType.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

