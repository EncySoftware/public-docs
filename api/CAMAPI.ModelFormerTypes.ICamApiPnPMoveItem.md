# <a id="CAMAPI_ModelFormerTypes_ICamApiPnPMoveItem"></a> Interface ICamApiPnPMoveItem

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[Guid("847064DE-CFC3-4859-9B7C-B91BEF2C25BF")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiPnPMoveItem
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiPnPMoveItem_Is6D"></a> Is6D

```csharp
bool Is6D { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiPnPMoveItem_MachineConfiguration"></a> MachineConfiguration

```csharp
ICamApiMachineConfiguration MachineConfiguration { get; }
```

#### Property Value

 [ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiPnPMoveItem_Matrix"></a> Matrix

```csharp
TST3DMatrix Matrix { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiPnPMoveItem_MotionType"></a> MotionType

```csharp
TModelFormerPnPMotionType MotionType { get; set; }
```

#### Property Value

 [TModelFormerPnPMotionType](CAMAPI.ModelFormerTypes.TModelFormerPnPMotionType.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiPnPMoveItem_RelativeTo"></a> RelativeTo

```csharp
TModelFormerPnPRelativeType RelativeTo { get; set; }
```

#### Property Value

 [TModelFormerPnPRelativeType](CAMAPI.ModelFormerTypes.TModelFormerPnPRelativeType.md)

