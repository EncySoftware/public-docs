# <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleLeads"></a> Interface ICamIpcLatheCycleLeads

Namespace: [CAMIPC.ModelFormerLatheTypes](CAMIPC.ModelFormerLatheTypes.md)  
Assembly: CAMIPC.ModelFormerLatheTypes.dll  

```csharp
[Guid("56567398-ACAA-4AB3-9797-70ECE0E489B5")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcLatheCycleLeads
```

## Methods

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleLeads_GetApproach_CAMAPI_ModelFormerLatheTypes_TLatheApproachMode__CAMAPI_ModelFormerLatheTypes_TLatheApproachFeed__"></a> GetApproach\(out TLatheApproachMode, out TLatheApproachFeed\)

```csharp
void GetApproach(out TLatheApproachMode Mode, out TLatheApproachFeed Feed)
```

#### Parameters

`Mode` [TLatheApproachMode](CAMAPI.ModelFormerLatheTypes.TLatheApproachMode.md)

`Feed` [TLatheApproachFeed](CAMAPI.ModelFormerLatheTypes.TLatheApproachFeed.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleLeads_GetEngage_CAMAPI_ModelFormerLatheTypes_TLatheEngageRetractType__System_Double__System_Double__"></a> GetEngage\(out TLatheEngageRetractType, out double, out double\)

```csharp
void GetEngage(out TLatheEngageRetractType LeadType, out double Angle, out double Length)
```

#### Parameters

`LeadType` [TLatheEngageRetractType](CAMAPI.ModelFormerLatheTypes.TLatheEngageRetractType.md)

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Length` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleLeads_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleLeads_GetRetract_CAMAPI_ModelFormerLatheTypes_TLatheEngageRetractType__System_Double__System_Double__"></a> GetRetract\(out TLatheEngageRetractType, out double, out double\)

```csharp
void GetRetract(out TLatheEngageRetractType LeadType, out double Angle, out double Length)
```

#### Parameters

`LeadType` [TLatheEngageRetractType](CAMAPI.ModelFormerLatheTypes.TLatheEngageRetractType.md)

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Length` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleLeads_SetApproach_CAMAPI_ModelFormerLatheTypes_TLatheApproachMode_CAMAPI_ModelFormerLatheTypes_TLatheApproachFeed_"></a> SetApproach\(TLatheApproachMode, TLatheApproachFeed\)

```csharp
void SetApproach(TLatheApproachMode Mode, TLatheApproachFeed Feed)
```

#### Parameters

`Mode` [TLatheApproachMode](CAMAPI.ModelFormerLatheTypes.TLatheApproachMode.md)

`Feed` [TLatheApproachFeed](CAMAPI.ModelFormerLatheTypes.TLatheApproachFeed.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleLeads_SetEngage_CAMAPI_ModelFormerLatheTypes_TLatheEngageRetractType_System_Double_System_Double_"></a> SetEngage\(TLatheEngageRetractType, double, double\)

```csharp
void SetEngage(TLatheEngageRetractType LeadType, double Angle, double Length)
```

#### Parameters

`LeadType` [TLatheEngageRetractType](CAMAPI.ModelFormerLatheTypes.TLatheEngageRetractType.md)

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Length` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleLeads_SetRetract_CAMAPI_ModelFormerLatheTypes_TLatheEngageRetractType_System_Double_System_Double_"></a> SetRetract\(TLatheEngageRetractType, double, double\)

```csharp
void SetRetract(TLatheEngageRetractType LeadType, double Angle, double Length)
```

#### Parameters

`LeadType` [TLatheEngageRetractType](CAMAPI.ModelFormerLatheTypes.TLatheEngageRetractType.md)

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Length` [double](https://learn.microsoft.com/dotnet/api/system.double)

