# <a id="CAMAPI_ModelFormerTypes_ICamApiThreePointsWebProbingCycle"></a> Interface ICamApiThreePointsWebProbingCycle

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("C4C9225B-AB90-48D2-A548-D24D28B54473")]
public interface ICamApiThreePointsWebProbingCycle
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiThreePointsWebProbingCycle_Depth"></a> Depth

```csharp
double Depth { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiThreePointsWebProbingCycle_SideClearance"></a> SideClearance

```csharp
double SideClearance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiThreePointsWebProbingCycle_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiThreePointsWebProbingCycle_TargetPoint1"></a> TargetPoint1

```csharp
TST3DPoint TargetPoint1 { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiThreePointsWebProbingCycle_TargetPoint2"></a> TargetPoint2

```csharp
TST3DPoint TargetPoint2 { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiThreePointsWebProbingCycle_TargetPoint3"></a> TargetPoint3

```csharp
TST3DPoint TargetPoint3 { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiThreePointsWebProbingCycle_TargetVector1"></a> TargetVector1

```csharp
TST3DPoint TargetVector1 { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiThreePointsWebProbingCycle_TargetVector2"></a> TargetVector2

```csharp
TST3DPoint TargetVector2 { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiThreePointsWebProbingCycle_TargetVector3"></a> TargetVector3

```csharp
TST3DPoint TargetVector3 { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiThreePointsWebProbingCycle_TopClearance"></a> TopClearance

```csharp
double TopClearance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiThreePointsWebProbingCycle_TopClearanceEnabled"></a> TopClearanceEnabled

```csharp
bool TopClearanceEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiThreePointsWebProbingCycle_Width"></a> Width

```csharp
double Width { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiThreePointsWebProbingCycle_SetFirstSideGeometryItem_System_String_"></a> SetFirstSideGeometryItem\(string\)

```csharp
void SetFirstSideGeometryItem(string FullName)
```

#### Parameters

`FullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ModelFormerTypes_ICamApiThreePointsWebProbingCycle_SetSecondSideGeometryItem_System_String_"></a> SetSecondSideGeometryItem\(string\)

```csharp
void SetSecondSideGeometryItem(string FullName)
```

#### Parameters

`FullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ModelFormerTypes_ICamApiThreePointsWebProbingCycle_SetTopSideGeometryItem_System_String_"></a> SetTopSideGeometryItem\(string\)

```csharp
void SetTopSideGeometryItem(string FullName)
```

#### Parameters

`FullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

