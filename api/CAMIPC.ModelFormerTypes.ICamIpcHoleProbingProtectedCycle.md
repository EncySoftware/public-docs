# <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle"></a> Interface ICamIpcHoleProbingProtectedCycle

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("56C33DE0-66C8-497B-B999-3A2D2B31D16D")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcHoleProbingProtectedCycle
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle_CenterPoint"></a> CenterPoint

```csharp
TST3DPoint CenterPoint { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle_Depth"></a> Depth

```csharp
double Depth { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle_Diameter"></a> Diameter

```csharp
double Diameter { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle_SideClearance"></a> SideClearance

```csharp
double SideClearance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle_TargetPoint"></a> TargetPoint

```csharp
TST3DPoint TargetPoint { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle_TargetVector"></a> TargetVector

```csharp
TST3DPoint TargetVector { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle_TopClearance"></a> TopClearance

```csharp
double TopClearance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle_TopClearanceEnabled"></a> TopClearanceEnabled

```csharp
bool TopClearanceEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle_GetCycleVariantIsAngular_System_Double__System_Int32__System_Double__"></a> GetCycleVariantIsAngular\(out double, out int, out double\)

```csharp
bool GetCycleVariantIsAngular(out double StartAngle, out int StepCnt, out double AngularStep)
```

#### Parameters

`StartAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StepCnt` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`AngularStep` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle_GetCycleVariantIsRectangular"></a> GetCycleVariantIsRectangular\(\)

```csharp
bool GetCycleVariantIsRectangular()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle_SetCycleVariantIsAngular_System_Double_System_Int32_System_Double_"></a> SetCycleVariantIsAngular\(double, int, double\)

```csharp
void SetCycleVariantIsAngular(double StartAngle, int StepCnt, double AngularStep)
```

#### Parameters

`StartAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StepCnt` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`AngularStep` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleProbingProtectedCycle_SetCycleVariantIsRectangular"></a> SetCycleVariantIsRectangular\(\)

```csharp
void SetCycleVariantIsRectangular()
```

