# <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetRoughing"></a> Interface ICamIpcLatheCycleOffsetRoughing

Namespace: [CAMIPC.ModelFormerLatheTypes](CAMIPC.ModelFormerLatheTypes.md)  
Assembly: CAMIPC.ModelFormerLatheTypes.dll  

```csharp
[Guid("9D374A96-D2AB-4939-A387-734CAB0DC341")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcLatheCycleOffsetRoughing
```

## Properties

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetRoughing_ArcRollMode"></a> ArcRollMode

```csharp
bool ArcRollMode { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetRoughing_AxialThickness"></a> AxialThickness

```csharp
double AxialThickness { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetRoughing_CompensationType"></a> CompensationType

```csharp
TLatheCompensationType CompensationType { get; set; }
```

#### Property Value

 [TLatheCompensationType](CAMAPI.ModelFormerLatheTypes.TLatheCompensationType.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetRoughing_FinishPass"></a> FinishPass

```csharp
bool FinishPass { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetRoughing_LengthCorrector"></a> LengthCorrector

```csharp
TLatheLengthCorrector LengthCorrector { get; set; }
```

#### Property Value

 [TLatheLengthCorrector](CAMAPI.ModelFormerLatheTypes.TLatheLengthCorrector.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetRoughing_PassCount"></a> PassCount

```csharp
int PassCount { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetRoughing_RadialThickness"></a> RadialThickness

```csharp
double RadialThickness { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetRoughing_GetCheckWorkpiece_System_Boolean__System_Double__System_Double__System_Double__System_Double__System_Double__"></a> GetCheckWorkpiece\(out bool, out double, out double, out double, out double, out double\)

```csharp
void GetCheckWorkpiece(out bool Enabled, out double SafeDist, out double StartEntryAmount, out double StopEntryAmount, out double IgnoreGaps, out double SwitchToRapidDist)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`SafeDist` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartEntryAmount` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StopEntryAmount` [double](https://learn.microsoft.com/dotnet/api/system.double)

`IgnoreGaps` [double](https://learn.microsoft.com/dotnet/api/system.double)

`SwitchToRapidDist` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetRoughing_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetRoughing_GetRoughStock_System_Double__System_Double__System_Double__"></a> GetRoughStock\(out double, out double, out double\)

```csharp
void GetRoughStock(out double Radial, out double Axial, out double Profile)
```

#### Parameters

`Radial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Axial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Profile` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetRoughing_GetStartPoint_System_Double__System_Double__"></a> GetStartPoint\(out double, out double\)

```csharp
void GetStartPoint(out double Radial, out double Axial)
```

#### Parameters

`Radial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Axial` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetRoughing_SetCheckWorkpiece_System_Boolean_System_Double_System_Double_System_Double_System_Double_System_Double_"></a> SetCheckWorkpiece\(bool, double, double, double, double, double\)

```csharp
void SetCheckWorkpiece(bool Enabled, double SafeDist, double StartEntryAmount, double StopEntryAmount, double IgnoreGaps, double SwitchToRapidDist)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`SafeDist` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartEntryAmount` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StopEntryAmount` [double](https://learn.microsoft.com/dotnet/api/system.double)

`IgnoreGaps` [double](https://learn.microsoft.com/dotnet/api/system.double)

`SwitchToRapidDist` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetRoughing_SetRoughStock_System_Double_System_Double_System_Double_"></a> SetRoughStock\(double, double, double\)

```csharp
void SetRoughStock(double Radial, double Axial, double Profile)
```

#### Parameters

`Radial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Axial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Profile` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetRoughing_SetStartPoint_System_Double_System_Double_"></a> SetStartPoint\(double, double\)

```csharp
void SetStartPoint(double Radial, double Axial)
```

#### Parameters

`Radial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Axial` [double](https://learn.microsoft.com/dotnet/api/system.double)

