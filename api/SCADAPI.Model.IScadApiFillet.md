# <a id="SCADAPI_Model_IScadApiFillet"></a> Interface IScadApiFillet

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[Guid("AC5EA983-DB0B-4902-B605-ACB3D4585089")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadApiFillet
```

## Methods

### <a id="SCADAPI_Model_IScadApiFillet_GetInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetInfo\(out TResultStatus\)

```csharp
TScadApiCornerInfo GetInfo(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiCornerInfo](SCADAPI.Model.TScadApiCornerInfo.md)

### <a id="SCADAPI_Model_IScadApiFillet_SetSize_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetSize\(double, out TResultStatus\)

```csharp
void SetSize(double Size, out TResultStatus Status)
```

#### Parameters

`Size` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

