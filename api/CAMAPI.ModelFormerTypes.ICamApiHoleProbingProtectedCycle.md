# <a id="CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle"></a> Interface ICamApiHoleProbingProtectedCycle

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("AFA470E6-78C5-494E-A80B-ED96E33A56C1")]
public interface ICamApiHoleProbingProtectedCycle
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle_CenterPoint"></a> CenterPoint

```csharp
TST3DPoint CenterPoint { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle_Depth"></a> Depth

```csharp
double Depth { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle_Diameter"></a> Diameter

```csharp
double Diameter { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle_SideClearance"></a> SideClearance

```csharp
double SideClearance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle_TargetPoint"></a> TargetPoint

```csharp
TST3DPoint TargetPoint { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle_TargetVector"></a> TargetVector

```csharp
TST3DPoint TargetVector { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle_TopClearance"></a> TopClearance

```csharp
double TopClearance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle_TopClearanceEnabled"></a> TopClearanceEnabled

```csharp
bool TopClearanceEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle_GetCycleVariantIsAngular_System_Double__System_Int32__System_Double__"></a> GetCycleVariantIsAngular\(out double, out int, out double\)

```csharp
bool GetCycleVariantIsAngular(out double StartAngle, out int StepCnt, out double AngularStep)
```

#### Parameters

`StartAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StepCnt` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`AngularStep` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle_GetCycleVariantIsRectangular"></a> GetCycleVariantIsRectangular\(\)

```csharp
bool GetCycleVariantIsRectangular()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle_SetCycleVariantIsAngular_System_Double_System_Int32_System_Double_"></a> SetCycleVariantIsAngular\(double, int, double\)

```csharp
void SetCycleVariantIsAngular(double StartAngle, int StepCnt, double AngularStep)
```

#### Parameters

`StartAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StepCnt` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`AngularStep` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle_SetCycleVariantIsRectangular"></a> SetCycleVariantIsRectangular\(\)

```csharp
void SetCycleVariantIsRectangular()
```

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleProbingProtectedCycle_SetFirstSideGeometryItem_System_String_"></a> SetFirstSideGeometryItem\(string\)

```csharp
void SetFirstSideGeometryItem(string FullName)
```

#### Parameters

`FullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

