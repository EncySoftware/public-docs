# <a id="CAMAPI_ModelFormerTypes_ICamApiWebProbingCycle"></a> Interface ICamApiWebProbingCycle

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("639EA2CE-6E38-4B89-ADB5-FAF09CA49758")]
public interface ICamApiWebProbingCycle
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiWebProbingCycle_Depth"></a> Depth

```csharp
double Depth { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiWebProbingCycle_SideClearance"></a> SideClearance

```csharp
double SideClearance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiWebProbingCycle_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiWebProbingCycle_TargetPoint1"></a> TargetPoint1

```csharp
TST3DPoint TargetPoint1 { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiWebProbingCycle_TargetPoint2"></a> TargetPoint2

```csharp
TST3DPoint TargetPoint2 { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiWebProbingCycle_TargetVector1"></a> TargetVector1

```csharp
TST3DPoint TargetVector1 { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiWebProbingCycle_TargetVector2"></a> TargetVector2

```csharp
TST3DPoint TargetVector2 { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiWebProbingCycle_TopClearance"></a> TopClearance

```csharp
double TopClearance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiWebProbingCycle_TopClearanceEnabled"></a> TopClearanceEnabled

```csharp
bool TopClearanceEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiWebProbingCycle_Width"></a> Width

```csharp
double Width { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiWebProbingCycle_SetFirstSideGeometryItem_System_String_"></a> SetFirstSideGeometryItem\(string\)

```csharp
void SetFirstSideGeometryItem(string FullName)
```

#### Parameters

`FullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ModelFormerTypes_ICamApiWebProbingCycle_SetSecondSideGeometryItem_System_String_"></a> SetSecondSideGeometryItem\(string\)

```csharp
void SetSecondSideGeometryItem(string FullName)
```

#### Parameters

`FullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

