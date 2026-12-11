# <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithReferenceToPrevious"></a> Interface ICamIpcModelFormerWithReferenceToPrevious

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("A6930D9A-0084-40A6-9340-F90F2E4B52D8")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcModelFormerWithReferenceToPrevious
```

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithReferenceToPrevious_AddEmptyWorkpiece"></a> AddEmptyWorkpiece\(\)

```csharp
ICamIpcEmptyWorkpieceModelItem AddEmptyWorkpiece()
```

#### Returns

 [ICamIpcEmptyWorkpieceModelItem](CAMIPC.ModelFormerTypes.ICamIpcEmptyWorkpieceModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithReferenceToPrevious_AddReference_CAMAPI_ModelFormerTypes_TModelFormerRefToPrevType_"></a> AddReference\(TModelFormerRefToPrevType\)

```csharp
ICamIpcModelItemReference AddReference(TModelFormerRefToPrevType RefType)
```

#### Parameters

`RefType` [TModelFormerRefToPrevType](CAMAPI.ModelFormerTypes.TModelFormerRefToPrevType.md)

#### Returns

 [ICamIpcModelItemReference](CAMIPC.ModelFormerTypes.ICamIpcModelItemReference.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithReferenceToPrevious_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

