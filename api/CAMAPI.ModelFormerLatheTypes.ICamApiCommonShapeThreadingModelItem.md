# <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonShapeThreadingModelItem"></a> Interface ICamApiCommonShapeThreadingModelItem

Namespace: [CAMAPI.ModelFormerLatheTypes](CAMAPI.ModelFormerLatheTypes.md)  
Assembly: CAMAPI.ModelFormerLatheTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("69E67FC6-28C2-499C-B608-7D0FCD6F512D")]
public interface ICamApiCommonShapeThreadingModelItem
```

## Properties

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonShapeThreadingModelItem_ActiveCycle"></a> ActiveCycle

```csharp
object ActiveCycle { get; }
```

#### Property Value

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonShapeThreadingModelItem_ActiveCycleType"></a> ActiveCycleType

```csharp
TLatheShapeThreadCycleType ActiveCycleType { get; }
```

#### Property Value

 [TLatheShapeThreadCycleType](CAMAPI.ModelFormerLatheTypes.TLatheShapeThreadCycleType.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonShapeThreadingModelItem_Common"></a> Common

```csharp
ICamApiLatheCycleCommon Common { get; }
```

#### Property Value

 [ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonShapeThreadingModelItem_Leads"></a> Leads

```csharp
ICamApiLatheCycleLeads Leads { get; }
```

#### Property Value

 [ICamApiLatheCycleLeads](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleLeads.md)

## Methods

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiCommonShapeThreadingModelItem_SetActiveCycle_CAMAPI_ModelFormerLatheTypes_TLatheShapeThreadCycleType_CAMAPI_ResultStatus_TResultStatus__"></a> SetActiveCycle\(TLatheShapeThreadCycleType, out TResultStatus\)

```csharp
void SetActiveCycle(TLatheShapeThreadCycleType CycleType, out TResultStatus ResultStatus)
```

#### Parameters

`CycleType` [TLatheShapeThreadCycleType](CAMAPI.ModelFormerLatheTypes.TLatheShapeThreadCycleType.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

