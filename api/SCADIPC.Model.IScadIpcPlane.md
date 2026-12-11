# <a id="SCADIPC_Model_IScadIpcPlane"></a> Interface IScadIpcPlane

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[Guid("EAB5E1ED-606D-5278-A90F-E5342E5EF592")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadIpcPlane
```

## Methods

### <a id="SCADIPC_Model_IScadIpcPlane_AddAngularDimension_SCADAPI_Model_TScadApiAngularDimensionGeometry_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddAngularDimension\(TScadApiAngularDimensionGeometry, ref TExecuteContext\)

```csharp
IScadIpcObject AddAngularDimension(TScadApiAngularDimensionGeometry Geometry, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Geometry` [TScadApiAngularDimensionGeometry](SCADAPI.Model.TScadApiAngularDimensionGeometry.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_AddArc_System_Double_System_Double_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddArc\(double, double, double, double, double, ref TExecuteContext\)

```csharp
IScadIpcObject AddArc(double CenterX, double CenterY, double Radius, double StartAngle, double SweepAngle, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CenterX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CenterY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`SweepAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_AddBlock_SCADIPC_Model_IScadIpcBlockBuilder_System_String_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddBlock\(IScadIpcBlockBuilder, string, double, double, ref TExecuteContext\)

```csharp
IScadIpcObject AddBlock(IScadIpcBlockBuilder Builder, string Name, double BaseX, double BaseY, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Builder` [IScadIpcBlockBuilder](SCADIPC.Model.IScadIpcBlockBuilder.md)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`BaseX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`BaseY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_AddChamfer_System_Int64_System_Int64_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddChamfer\(long, long, double, double, double, ref TExecuteContext\)

```csharp
IScadIpcObject AddChamfer(long FirstId, long SecondId, double X, double Y, double Size, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FirstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`SecondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Size` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_AddCircle_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddCircle\(double, double, double, ref TExecuteContext\)

```csharp
IScadIpcObject AddCircle(double CenterX, double CenterY, double Radius, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CenterX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CenterY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_AddConstraint_SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int64_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddConstraint\(TScadApiLinkKind, long, long, ref TExecuteContext\)

```csharp
IScadIpcLink AddConstraint(TScadApiLinkKind Kind, long FirstId, long SecondId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`FirstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`SecondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)

### <a id="SCADIPC_Model_IScadIpcPlane_AddCreationLink_SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int32_System_Int64_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddCreationLink\(TScadApiLinkKind, long, int, long, int, ref TExecuteContext\)

```csharp
IScadIpcLink AddCreationLink(TScadApiLinkKind Kind, long FirstId, int FirstPoint, long SecondId, int SecondPoint, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`FirstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`FirstPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`SecondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`SecondPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)

### <a id="SCADIPC_Model_IScadIpcPlane_AddDatum_SCADIPC_Model_IScadIpcDatumParameters_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddDatum\(IScadIpcDatumParameters, ref TExecuteContext\)

```csharp
IScadIpcObject AddDatum(IScadIpcDatumParameters Parameters, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Parameters` [IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_AddFillet_System_Int64_System_Int64_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddFillet\(long, long, double, double, double, ref TExecuteContext\)

```csharp
IScadIpcObject AddFillet(long FirstId, long SecondId, double X, double Y, double Size, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FirstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`SecondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Size` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_AddFunctionProfile_System_String_System_String_System_Double_System_Double_System_Int32_System_Boolean_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddFunctionProfile\(string, string, double, double, int, bool, double, double, double, ref TExecuteContext\)

```csharp
IScadIpcObject AddFunctionProfile(string ExpressionX, string ExpressionY, double ArgumentMinimum, double ArgumentMaximum, int Steps, bool Polar, double InsertX, double InsertY, double Rotation, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExpressionX` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExpressionY` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ArgumentMinimum` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ArgumentMaximum` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Steps` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Polar` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`InsertX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`InsertY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Rotation` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_AddHatch_SCADAPI_Model_TScadApiHatchGeometry_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddHatch\(TScadApiHatchGeometry, ref TExecuteContext\)

```csharp
IScadIpcObject AddHatch(TScadApiHatchGeometry Geometry, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Geometry` [TScadApiHatchGeometry](SCADAPI.Model.TScadApiHatchGeometry.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_AddLeader_SCADIPC_Model_IScadIpcLeaderParameters_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddLeader\(IScadIpcLeaderParameters, ref TExecuteContext\)

```csharp
IScadIpcObject AddLeader(IScadIpcLeaderParameters Parameters, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Parameters` [IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_AddLine_System_Double_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddLine\(double, double, double, double, ref TExecuteContext\)

```csharp
IScadIpcObject AddLine(double X1, double Y1, double X2, double Y2, ref TExecuteContext ExecuteContext)
```

#### Parameters

`X1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`X2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_AddLinearDimension_SCADAPI_Model_TScadApiLinearDimensionGeometry_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddLinearDimension\(TScadApiLinearDimensionGeometry, ref TExecuteContext\)

```csharp
IScadIpcObject AddLinearDimension(TScadApiLinearDimensionGeometry Geometry, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Geometry` [TScadApiLinearDimensionGeometry](SCADAPI.Model.TScadApiLinearDimensionGeometry.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_AddLock_SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddLock\(TScadApiLinkKind, long, int, ref TExecuteContext\)

```csharp
IScadIpcLink AddLock(TScadApiLinkKind Kind, long ObjectId, int Point, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`ObjectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Point` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)

### <a id="SCADIPC_Model_IScadIpcPlane_AddPoint_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddPoint\(double, double, ref TExecuteContext\)

```csharp
IScadIpcObject AddPoint(double X, double Y, ref TExecuteContext ExecuteContext)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_AddProfile_SCADIPC_Model_IScadIpcProfileGeometry_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddProfile\(IScadIpcProfileGeometry, ref TExecuteContext\)

```csharp
IScadIpcObject AddProfile(IScadIpcProfileGeometry Geometry, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Geometry` [IScadIpcProfileGeometry](SCADIPC.Model.IScadIpcProfileGeometry.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_AddRadialDimension_SCADAPI_Model_TScadApiRadialDimensionGeometry_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddRadialDimension\(TScadApiRadialDimensionGeometry, ref TExecuteContext\)

```csharp
IScadIpcObject AddRadialDimension(TScadApiRadialDimensionGeometry Geometry, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Geometry` [TScadApiRadialDimensionGeometry](SCADAPI.Model.TScadApiRadialDimensionGeometry.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_AddRectangle_System_Double_System_Double_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddRectangle\(double, double, double, double, double, ref TExecuteContext\)

```csharp
IScadIpcObject AddRectangle(double X, double Y, double Width, double Height, double Angle, ref TExecuteContext ExecuteContext)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Width` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Height` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_AddRoughness_SCADIPC_Model_IScadIpcRoughnessParameters_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddRoughness\(IScadIpcRoughnessParameters, ref TExecuteContext\)

```csharp
IScadIpcObject AddRoughness(IScadIpcRoughnessParameters Parameters, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Parameters` [IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_AddSpiral_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Int32_System_Boolean_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddSpiral\(double, double, double, double, double, double, int, bool, double, ref TExecuteContext\)

```csharp
IScadIpcObject AddSpiral(double CenterX, double CenterY, double StartX, double StartY, double EndX, double EndY, int Loops, bool CounterClockwise, double Deviation, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CenterX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CenterY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`EndX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`EndY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Loops` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`CounterClockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Deviation` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_AddSpline_SCADIPC_Model_IScadIpcSplineGeometry_System_Boolean_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddSpline\(IScadIpcSplineGeometry, bool, double, double, double, ref TExecuteContext\)

```csharp
IScadIpcObject AddSpline(IScadIpcSplineGeometry Geometry, bool Closed, double ApproximationTolerance, double InAngle, double OutAngle, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Geometry` [IScadIpcSplineGeometry](SCADIPC.Model.IScadIpcSplineGeometry.md)

`Closed` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ApproximationTolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`InAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`OutAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_AddText_SCADIPC_Model_IScadIpcTextParameters_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddText\(IScadIpcTextParameters, ref TExecuteContext\)

```csharp
IScadIpcObject AddText(IScadIpcTextParameters Parameters, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Parameters` [IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_AddToleranceFrame_SCADIPC_Model_IScadIpcToleranceFrameParameters_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddToleranceFrame\(IScadIpcToleranceFrameParameters, ref TExecuteContext\)

```csharp
IScadIpcObject AddToleranceFrame(IScadIpcToleranceFrameParameters Parameters, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Parameters` [IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_CopyObject_System_Int64_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> CopyObject\(long, string, ref TExecuteContext\)

```csharp
IScadIpcObject CopyObject(long Id, string Name, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_CreateBlockBuilder_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateBlockBuilder\(ref TExecuteContext\)

```csharp
IScadIpcBlockBuilder CreateBlockBuilder(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcBlockBuilder](SCADIPC.Model.IScadIpcBlockBuilder.md)

### <a id="SCADIPC_Model_IScadIpcPlane_CreateDatumParameters_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateDatumParameters\(ref TExecuteContext\)

```csharp
IScadIpcDatumParameters CreateDatumParameters(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)

### <a id="SCADIPC_Model_IScadIpcPlane_CreateLeaderParameters_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateLeaderParameters\(ref TExecuteContext\)

```csharp
IScadIpcLeaderParameters CreateLeaderParameters(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)

### <a id="SCADIPC_Model_IScadIpcPlane_CreateProfileGeometry_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateProfileGeometry\(ref TExecuteContext\)

```csharp
IScadIpcProfileGeometry CreateProfileGeometry(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcProfileGeometry](SCADIPC.Model.IScadIpcProfileGeometry.md)

### <a id="SCADIPC_Model_IScadIpcPlane_CreateRoughnessParameters_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateRoughnessParameters\(ref TExecuteContext\)

```csharp
IScadIpcRoughnessParameters CreateRoughnessParameters(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcRoughnessParameters](SCADIPC.Model.IScadIpcRoughnessParameters.md)

### <a id="SCADIPC_Model_IScadIpcPlane_CreateSplineGeometry_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateSplineGeometry\(ref TExecuteContext\)

```csharp
IScadIpcSplineGeometry CreateSplineGeometry(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcSplineGeometry](SCADIPC.Model.IScadIpcSplineGeometry.md)

### <a id="SCADIPC_Model_IScadIpcPlane_CreateTextParameters_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateTextParameters\(ref TExecuteContext\)

```csharp
IScadIpcTextParameters CreateTextParameters(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)

### <a id="SCADIPC_Model_IScadIpcPlane_CreateToleranceFrameParameters_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateToleranceFrameParameters\(ref TExecuteContext\)

```csharp
IScadIpcToleranceFrameParameters CreateToleranceFrameParameters(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)

### <a id="SCADIPC_Model_IScadIpcPlane_DeleteLink_System_Int64_CAMIPC_ExecuteContext_TExecuteContext__"></a> DeleteLink\(long, ref TExecuteContext\)

```csharp
void DeleteLink(long LinkId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`LinkId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcPlane_DeleteObject_System_Int64_CAMIPC_ExecuteContext_TExecuteContext__"></a> DeleteObject\(long, ref TExecuteContext\)

```csharp
void DeleteObject(long Id, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcPlane_FindLink_System_Int64_CAMIPC_ExecuteContext_TExecuteContext__"></a> FindLink\(long, ref TExecuteContext\)

```csharp
IScadIpcLink FindLink(long LinkId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`LinkId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)

### <a id="SCADIPC_Model_IScadIpcPlane_FindLinkBetween_SCADAPI_Model_TScadApiLinkKind_System_Int64_System_Int32_System_Int64_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> FindLinkBetween\(TScadApiLinkKind, long, int, long, int, ref TExecuteContext\)

```csharp
IScadIpcLink FindLinkBetween(TScadApiLinkKind Kind, long FirstId, int FirstPoint, long SecondId, int SecondPoint, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Kind` [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

`FirstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`FirstPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`SecondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`SecondPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)

### <a id="SCADIPC_Model_IScadIpcPlane_FindObject_System_Int64_CAMIPC_ExecuteContext_TExecuteContext__"></a> FindObject\(long, ref TExecuteContext\)

```csharp
IScadIpcObject FindObject(long Id, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_GetInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInfo\(ref TExecuteContext\)

```csharp
TScadApiPlaneInfo GetInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiPlaneInfo](SCADAPI.Model.TScadApiPlaneInfo.md)

### <a id="SCADIPC_Model_IScadIpcPlane_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcPlane_GetLink_System_Int64_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetLink\(long, int, ref TExecuteContext\)

```csharp
IScadIpcLink GetLink(long ObjectId, int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ObjectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcLink](SCADIPC.Model.IScadIpcLink.md)

### <a id="SCADIPC_Model_IScadIpcPlane_GetLinkCount_System_Int64_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetLinkCount\(long, ref TExecuteContext\)

```csharp
int GetLinkCount(long ObjectId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ObjectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_Model_IScadIpcPlane_GetMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMatrix\(ref TExecuteContext\)

```csharp
TST3DMatrix GetMatrix(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="SCADIPC_Model_IScadIpcPlane_GetName_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetName\(ref TExecuteContext\)

```csharp
string GetName(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcPlane_GetObject_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetObject\(int, ref TExecuteContext\)

```csharp
IScadIpcObject GetObject(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcObject](SCADIPC.Model.IScadIpcObject.md)

### <a id="SCADIPC_Model_IScadIpcPlane_GetObjectCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetObjectCount\(ref TExecuteContext\)

```csharp
int GetObjectCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_Model_IScadIpcPlane_GetSnapEnabled_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSnapEnabled\(ref TExecuteContext\)

```csharp
bool GetSnapEnabled(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_Model_IScadIpcPlane_GetVisible_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetVisible\(ref TExecuteContext\)

```csharp
bool GetVisible(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_Model_IScadIpcPlane_SetMatrix_STTypes_TST3DMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetMatrix\(TST3DMatrix, ref TExecuteContext\)

```csharp
void SetMatrix(TST3DMatrix Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcPlane_SetName_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetName\(string, ref TExecuteContext\)

```csharp
void SetName(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcPlane_SetSnapEnabled_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetSnapEnabled\(bool, ref TExecuteContext\)

```csharp
void SetSnapEnabled(bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcPlane_SetVisible_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetVisible\(bool, ref TExecuteContext\)

```csharp
void SetVisible(bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

