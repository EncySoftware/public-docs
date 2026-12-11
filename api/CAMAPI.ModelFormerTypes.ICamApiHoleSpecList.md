# <a id="CAMAPI_ModelFormerTypes_ICamApiHoleSpecList"></a> Interface ICamApiHoleSpecList

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("9A908596-413A-4988-8861-F9BEF77BA68D")]
public interface ICamApiHoleSpecList
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleSpecList_BottomLevel"></a> BottomLevel

```csharp
double BottomLevel { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleSpecList_BottomLevelMode"></a> BottomLevelMode

```csharp
THoleBottomLevelMode BottomLevelMode { get; set; }
```

#### Property Value

 [THoleBottomLevelMode](CAMAPI.ModelFormerTypes.THoleBottomLevelMode.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleSpecList_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleSpecList_LCS"></a> LCS

```csharp
TST3DMatrix LCS { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleSpecList_TopLevel"></a> TopLevel

```csharp
double TopLevel { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleSpecList_TopLevelMode"></a> TopLevelMode

```csharp
THoleTopLevelMode TopLevelMode { get; set; }
```

#### Property Value

 [THoleTopLevelMode](CAMAPI.ModelFormerTypes.THoleTopLevelMode.md)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleSpecList_AddAngular_System_Double_System_Double_System_Int32_System_Int32_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_"></a> AddAngular\(double, double, int, int, double, double, double, double, double, double\)

```csharp
void AddAngular(double StartX, double StartY, int Rows, int Cols, double StepX, double StepY, double OddRowOffsetX, double OddRowOffsetY, double Angle, double Diameter)
```

#### Parameters

`StartX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Rows` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Cols` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`StepX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StepY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`OddRowOffsetX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`OddRowOffsetY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Diameter` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleSpecList_AddCircular_System_Double_System_Double_System_Int32_System_Double_System_Double_System_Double_System_Double_"></a> AddCircular\(double, double, int, double, double, double, double\)

```csharp
void AddCircular(double CenterX, double CenterY, int Count, double Radius, double StartAngle, double AngleStep, double Diameter)
```

#### Parameters

`CenterX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CenterY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Count` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`AngleStep` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Diameter` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleSpecList_AddConcentric_System_Double_System_Double_System_Int32_System_Int32_System_Double_System_Double_System_Double_System_Double_System_Double_"></a> AddConcentric\(double, double, int, int, double, double, double, double, double\)

```csharp
void AddConcentric(double CenterX, double CenterY, int HolesPerCircle, int Circles, double StartRadius, double Distance, double StartAngle, double AngleStep, double Diameter)
```

#### Parameters

`CenterX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CenterY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`HolesPerCircle` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Circles` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`StartRadius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Distance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`AngleStep` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Diameter` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleSpecList_AddLinear_System_Double_System_Double_System_Int32_System_Int32_System_Double_System_Double_System_Double_System_Double_"></a> AddLinear\(double, double, int, int, double, double, double, double\)

```csharp
void AddLinear(double StartX, double StartY, int Rows, int Cols, double StepX, double StepY, double Angle, double Diameter)
```

#### Parameters

`StartX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Rows` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Cols` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`StepX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StepY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Diameter` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleSpecList_AddOne_STTypes_TST3DMatrix_System_Double_"></a> AddOne\(TST3DMatrix, double\)

```csharp
void AddOne(TST3DMatrix HoleLCS, double Diameter)
```

#### Parameters

`HoleLCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

`Diameter` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleSpecList_AddParallelogram_System_Double_System_Double_System_Int32_System_Int32_System_Double_System_Double_System_Double_System_Double_CAMAPI_ModelFormerTypes_THolePatternParallelogramStepMode_System_Double_"></a> AddParallelogram\(double, double, int, int, double, double, double, double, THolePatternParallelogramStepMode, double\)

```csharp
void AddParallelogram(double StartX, double StartY, int Rows, int Cols, double StepX, double StepY, double Angle1, double Angle2, THolePatternParallelogramStepMode StepMode, double Diameter)
```

#### Parameters

`StartX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Rows` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Cols` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`StepX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StepY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Angle1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Angle2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StepMode` [THolePatternParallelogramStepMode](CAMAPI.ModelFormerTypes.THolePatternParallelogramStepMode.md)

`Diameter` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiHoleSpecList_Clear"></a> Clear\(\)

```csharp
void Clear()
```

