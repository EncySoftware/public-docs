# <a id="SCADAPI_Model_IScadApiPoint"></a> Interface IScadApiPoint

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("8C8BF4AC-E84A-4781-97AF-E68BC1DE28B5")]
public interface IScadApiPoint
```

## Methods

### <a id="SCADAPI_Model_IScadApiPoint_GetInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetInfo\(out TResultStatus\)

```csharp
TScadApiPointInfo GetInfo(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiPointInfo](SCADAPI.Model.TScadApiPointInfo.md)

### <a id="SCADAPI_Model_IScadApiPoint_SetPosition_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetPosition\(double, double, out TResultStatus\)

```csharp
void SetPosition(double X, double Y, out TResultStatus Status)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

