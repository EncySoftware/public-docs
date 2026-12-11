# <a id="CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem"></a> Interface ICamIpcPointWeldingWeldItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("AECBF731-1E4E-44E2-9D93-64CA61B2E1EC")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcPointWeldingWeldItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem_FixVector"></a> FixVector

```csharp
bool FixVector { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem_Matrix"></a> Matrix

```csharp
TST3DMatrix Matrix { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem_MotionType"></a> MotionType

```csharp
TModelFormerPointWeldingMotionType MotionType { get; set; }
```

#### Property Value

 [TModelFormerPointWeldingMotionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingMotionType.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem_PointEnabled"></a> PointEnabled

```csharp
bool PointEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem_PosAngle"></a> PosAngle

```csharp
double PosAngle { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem_PosLength"></a> PosLength

```csharp
double PosLength { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem_PositionType"></a> PositionType

```csharp
TModelFormerPointWeldingPositionType PositionType { get; set; }
```

#### Property Value

 [TModelFormerPointWeldingPositionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingPositionType.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem_Use6D"></a> Use6D

```csharp
bool Use6D { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPointWeldingWeldItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

