# <a id="SCADAPI_Model_IScadApiChamfer"></a> Interface IScadApiChamfer

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("A2D7B339-D7BE-45A0-A0F2-5AC50BF6C758")]
public interface IScadApiChamfer
```

## Methods

### <a id="SCADAPI_Model_IScadApiChamfer_GetInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetInfo\(out TResultStatus\)

```csharp
TScadApiCornerInfo GetInfo(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiCornerInfo](SCADAPI.Model.TScadApiCornerInfo.md)

### <a id="SCADAPI_Model_IScadApiChamfer_SetSize_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetSize\(double, out TResultStatus\)

```csharp
void SetSize(double Size, out TResultStatus Status)
```

#### Parameters

`Size` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

