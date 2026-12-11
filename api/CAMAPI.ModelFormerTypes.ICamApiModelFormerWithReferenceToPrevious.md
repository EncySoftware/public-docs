# <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithReferenceToPrevious"></a> Interface ICamApiModelFormerWithReferenceToPrevious

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[Guid("A6930D9A-0084-40A6-9340-F90F2E4B52D8")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiModelFormerWithReferenceToPrevious
```

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithReferenceToPrevious_AddEmptyWorkpiece_CAMAPI_ResultStatus_TResultStatus__"></a> AddEmptyWorkpiece\(out TResultStatus\)

```csharp
ICamApiEmptyWorkpieceModelItem AddEmptyWorkpiece(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiEmptyWorkpieceModelItem](CAMAPI.ModelFormerTypes.ICamApiEmptyWorkpieceModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithReferenceToPrevious_AddReference_CAMAPI_ModelFormerTypes_TModelFormerRefToPrevType_CAMAPI_ResultStatus_TResultStatus__"></a> AddReference\(TModelFormerRefToPrevType, out TResultStatus\)

```csharp
ICamApiModelItemReference AddReference(TModelFormerRefToPrevType RefType, out TResultStatus ret)
```

#### Parameters

`RefType` [TModelFormerRefToPrevType](CAMAPI.ModelFormerTypes.TModelFormerRefToPrevType.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiModelItemReference](CAMAPI.ModelFormerTypes.ICamApiModelItemReference.md)

