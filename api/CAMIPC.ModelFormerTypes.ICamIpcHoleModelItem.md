# <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleModelItem"></a> Interface ICamIpcHoleModelItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("6C15591B-B075-4DFB-8293-F09E758F72D0")]
public interface ICamIpcHoleModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleModelItem_AxisInverted"></a> AxisInverted

```csharp
bool AxisInverted { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleModelItem_BottomLevel"></a> BottomLevel

```csharp
double BottomLevel { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleModelItem_BottomLevelMode"></a> BottomLevelMode

```csharp
THoleBottomLevelMode BottomLevelMode { get; set; }
```

#### Property Value

 [THoleBottomLevelMode](CAMAPI.ModelFormerTypes.THoleBottomLevelMode.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleModelItem_Diameter"></a> Diameter

```csharp
double Diameter { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleModelItem_DrillTipCompensation"></a> DrillTipCompensation

```csharp
THoleDrillTipCompensation DrillTipCompensation { get; set; }
```

#### Property Value

 [THoleDrillTipCompensation](CAMAPI.ModelFormerTypes.THoleDrillTipCompensation.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleModelItem_DrillTipLength"></a> DrillTipLength

```csharp
double DrillTipLength { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleModelItem_HoleLCS"></a> HoleLCS

```csharp
TST3DMatrix HoleLCS { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleModelItem_TopLevel"></a> TopLevel

```csharp
double TopLevel { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleModelItem_TopLevelMode"></a> TopLevelMode

```csharp
THoleTopLevelMode TopLevelMode { get; set; }
```

#### Property Value

 [THoleTopLevelMode](CAMAPI.ModelFormerTypes.THoleTopLevelMode.md)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcHoleModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

