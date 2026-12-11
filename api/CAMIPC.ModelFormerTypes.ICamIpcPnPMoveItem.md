# <a id="CAMIPC_ModelFormerTypes_ICamIpcPnPMoveItem"></a> Interface ICamIpcPnPMoveItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("22977772-32A2-4479-9EB4-A45533E07C42")]
public interface ICamIpcPnPMoveItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPnPMoveItem_Is6D"></a> Is6D

```csharp
bool Is6D { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPnPMoveItem_Matrix"></a> Matrix

```csharp
TST3DMatrix Matrix { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPnPMoveItem_MotionType"></a> MotionType

```csharp
TModelFormerPnPMotionType MotionType { get; set; }
```

#### Property Value

 [TModelFormerPnPMotionType](CAMAPI.ModelFormerTypes.TModelFormerPnPMotionType.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPnPMoveItem_RelativeTo"></a> RelativeTo

```csharp
TModelFormerPnPRelativeType RelativeTo { get; set; }
```

#### Property Value

 [TModelFormerPnPRelativeType](CAMAPI.ModelFormerTypes.TModelFormerPnPRelativeType.md)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPnPMoveItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

