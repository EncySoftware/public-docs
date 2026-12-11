# <a id="SCADAPI_Model_IScadApiLine"></a> Interface IScadApiLine

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("5A8337AD-30A0-416A-A343-AE838F398867")]
public interface IScadApiLine
```

## Methods

### <a id="SCADAPI_Model_IScadApiLine_GetInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetInfo\(out TResultStatus\)

```csharp
TScadApiLineInfo GetInfo(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiLineInfo](SCADAPI.Model.TScadApiLineInfo.md)

### <a id="SCADAPI_Model_IScadApiLine_SetEndpoints_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetEndpoints\(double, double, double, double, out TResultStatus\)

```csharp
void SetEndpoints(double X1, double Y1, double X2, double Y2, out TResultStatus Status)
```

#### Parameters

`X1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`X2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

