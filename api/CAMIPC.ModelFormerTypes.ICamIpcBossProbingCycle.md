# <a id="CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle"></a> Interface ICamIpcBossProbingCycle

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("2CF37708-A3D2-41C9-9E8E-D692C34F0F30")]
public interface ICamIpcBossProbingCycle
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle_CenterPoint"></a> CenterPoint

```csharp
TST3DPoint CenterPoint { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle_Depth"></a> Depth

```csharp
double Depth { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle_Diameter"></a> Diameter

```csharp
double Diameter { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle_SideClearance"></a> SideClearance

```csharp
double SideClearance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle_TargetPoint"></a> TargetPoint

```csharp
TST3DPoint TargetPoint { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle_TargetVector"></a> TargetVector

```csharp
TST3DPoint TargetVector { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle_TopClearance"></a> TopClearance

```csharp
double TopClearance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle_TopClearanceEnabled"></a> TopClearanceEnabled

```csharp
bool TopClearanceEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle_GetCycleVariantIsAngular_System_Double__System_Int32__System_Double__"></a> GetCycleVariantIsAngular\(out double, out int, out double\)

```csharp
bool GetCycleVariantIsAngular(out double StartAngle, out int StepCnt, out double AngularStep)
```

#### Parameters

`StartAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StepCnt` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`AngularStep` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle_GetCycleVariantIsRectangular"></a> GetCycleVariantIsRectangular\(\)

```csharp
bool GetCycleVariantIsRectangular()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle_SetCycleVariantIsAngular_System_Double_System_Int32_System_Double_"></a> SetCycleVariantIsAngular\(double, int, double\)

```csharp
void SetCycleVariantIsAngular(double StartAngle, int StepCnt, double AngularStep)
```

#### Parameters

`StartAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StepCnt` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`AngularStep` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBossProbingCycle_SetCycleVariantIsRectangular"></a> SetCycleVariantIsRectangular\(\)

```csharp
void SetCycleVariantIsRectangular()
```

