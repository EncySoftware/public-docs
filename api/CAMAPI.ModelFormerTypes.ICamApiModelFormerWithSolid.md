# <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithSolid"></a> Interface ICamApiModelFormerWithSolid

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("59307FF5-ECFC-4592-A693-CEA6A565C0A5")]
public interface ICamApiModelFormerWithSolid
```

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithSolid_AddSolidSelected_System_Double_System_Double_System_Double_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> AddSolidSelected\(double, double, double, bool, out TResultStatus\)

```csharp
ICamApiListModelItem AddSolidSelected(double SewTolerance, double Stock, double BottomLevel, bool UseBottomLevel, out TResultStatus ResultStatus)
```

#### Parameters

`SewTolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Stock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`BottomLevel` [double](https://learn.microsoft.com/dotnet/api/system.double)

`UseBottomLevel` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)

