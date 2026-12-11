# <a id="SCADAPI_Model_IScadApiCircle"></a> Interface IScadApiCircle

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[Guid("B4206317-42BF-4093-B5F1-72BD721591C4")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadApiCircle
```

## Methods

### <a id="SCADAPI_Model_IScadApiCircle_GetInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetInfo\(out TResultStatus\)

```csharp
TScadApiCircleInfo GetInfo(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiCircleInfo](SCADAPI.Model.TScadApiCircleInfo.md)

### <a id="SCADAPI_Model_IScadApiCircle_SetGeometry_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetGeometry\(double, double, double, out TResultStatus\)

```csharp
void SetGeometry(double CenterX, double CenterY, double Radius, out TResultStatus Status)
```

#### Parameters

`CenterX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CenterY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

