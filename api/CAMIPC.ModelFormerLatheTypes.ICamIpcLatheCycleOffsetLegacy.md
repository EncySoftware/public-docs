# <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetLegacy"></a> Interface ICamIpcLatheCycleOffsetLegacy

Namespace: [CAMIPC.ModelFormerLatheTypes](CAMIPC.ModelFormerLatheTypes.md)  
Assembly: CAMIPC.ModelFormerLatheTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("BDA3F804-7B71-49D8-BA66-1D26032489B2")]
public interface ICamIpcLatheCycleOffsetLegacy
```

## Properties

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetLegacy_ArcRollMode"></a> ArcRollMode

```csharp
bool ArcRollMode { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetLegacy_AxialThickness"></a> AxialThickness

```csharp
double AxialThickness { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetLegacy_CompensationType"></a> CompensationType

```csharp
TLatheCompensationType CompensationType { get; set; }
```

#### Property Value

 [TLatheCompensationType](CAMAPI.ModelFormerLatheTypes.TLatheCompensationType.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetLegacy_FinishPass"></a> FinishPass

```csharp
bool FinishPass { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetLegacy_LengthCorrector"></a> LengthCorrector

```csharp
TLatheLengthCorrector LengthCorrector { get; set; }
```

#### Property Value

 [TLatheLengthCorrector](CAMAPI.ModelFormerLatheTypes.TLatheLengthCorrector.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetLegacy_PassCount"></a> PassCount

```csharp
int PassCount { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetLegacy_RadialThickness"></a> RadialThickness

```csharp
double RadialThickness { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetLegacy_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetLegacy_GetRoughStock_System_Double__System_Double__System_Double__"></a> GetRoughStock\(out double, out double, out double\)

```csharp
void GetRoughStock(out double Radial, out double Axial, out double Profile)
```

#### Parameters

`Radial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Axial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Profile` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetLegacy_GetStartPoint_System_Double__System_Double__"></a> GetStartPoint\(out double, out double\)

```csharp
void GetStartPoint(out double Radial, out double Axial)
```

#### Parameters

`Radial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Axial` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetLegacy_SetRoughStock_System_Double_System_Double_System_Double_"></a> SetRoughStock\(double, double, double\)

```csharp
void SetRoughStock(double Radial, double Axial, double Profile)
```

#### Parameters

`Radial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Axial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Profile` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleOffsetLegacy_SetStartPoint_System_Double_System_Double_"></a> SetStartPoint\(double, double\)

```csharp
void SetStartPoint(double Radial, double Axial)
```

#### Parameters

`Radial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Axial` [double](https://learn.microsoft.com/dotnet/api/system.double)

