# <a id="SCADAPI_Model_IScadApiArc"></a> Interface IScadApiArc

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[Guid("F0469FC0-3E0B-4981-BB69-689DC1A0C19A")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadApiArc
```

## Methods

### <a id="SCADAPI_Model_IScadApiArc_GetInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetInfo\(out TResultStatus\)

```csharp
TScadApiArcInfo GetInfo(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiArcInfo](SCADAPI.Model.TScadApiArcInfo.md)

### <a id="SCADAPI_Model_IScadApiArc_SetGeometry_System_Double_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetGeometry\(double, double, double, double, double, out TResultStatus\)

```csharp
void SetGeometry(double CenterX, double CenterY, double Radius, double StartAngle, double SweepAngle, out TResultStatus Status)
```

#### Parameters

`CenterX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CenterY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`SweepAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

