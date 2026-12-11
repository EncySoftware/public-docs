# <a id="CAMIPC_ModelFormerTypes_ICamIpcPnPClearanceItem"></a> Interface ICamIpcPnPClearanceItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("DFAE833C-B63A-4E7F-8066-D0737BCEFEF5")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcPnPClearanceItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPnPClearanceItem_AxesMode"></a> AxesMode

```csharp
TModelFormerPnPAxesMode AxesMode { get; set; }
```

#### Property Value

 [TModelFormerPnPAxesMode](CAMAPI.ModelFormerTypes.TModelFormerPnPAxesMode.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPnPClearanceItem_MotionType"></a> MotionType

```csharp
TModelFormerPnPMotionType MotionType { get; set; }
```

#### Property Value

 [TModelFormerPnPMotionType](CAMAPI.ModelFormerTypes.TModelFormerPnPMotionType.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPnPClearanceItem_PosLength"></a> PosLength

```csharp
double PosLength { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPnPClearanceItem_PositionType"></a> PositionType

```csharp
TModelFormerPnPClearanceType PositionType { get; set; }
```

#### Property Value

 [TModelFormerPnPClearanceType](CAMAPI.ModelFormerTypes.TModelFormerPnPClearanceType.md)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPnPClearanceItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

