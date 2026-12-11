# <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithTurnWorkpiece"></a> Interface ICamApiModelFormerWithTurnWorkpiece

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[Guid("98805627-A257-4103-B607-000CF75E49B0")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiModelFormerWithTurnWorkpiece
```

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithTurnWorkpiece_AddTurnWorkpiece_CAMAPI_ModelFormerTypes_TCylinderAxisType_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> AddTurnWorkpiece\(TCylinderAxisType, bool, out TResultStatus\)

```csharp
ICamApiTurnWorkpieceModelItem AddTurnWorkpiece(TCylinderAxisType Axis, bool CenterIsCenterOfBox, out TResultStatus ret)
```

#### Parameters

`Axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`CenterIsCenterOfBox` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiTurnWorkpieceModelItem](CAMAPI.ModelFormerTypes.ICamApiTurnWorkpieceModelItem.md)

