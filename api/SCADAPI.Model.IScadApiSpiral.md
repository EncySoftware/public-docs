# <a id="SCADAPI_Model_IScadApiSpiral"></a> Interface IScadApiSpiral

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("6ED6A2D5-AAB2-4422-9CF1-4E64CDE63A5F")]
public interface IScadApiSpiral
```

## Methods

### <a id="SCADAPI_Model_IScadApiSpiral_GetInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetInfo\(out TResultStatus\)

```csharp
TScadApiSpiralInfo GetInfo(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiSpiralInfo](SCADAPI.Model.TScadApiSpiralInfo.md)

### <a id="SCADAPI_Model_IScadApiSpiral_SetGeometry_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Int32_System_Boolean_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetGeometry\(double, double, double, double, double, double, int, bool, double, out TResultStatus\)

```csharp
void SetGeometry(double CenterX, double CenterY, double StartX, double StartY, double EndX, double EndY, int Loops, bool CounterClockwise, double Deviation, out TResultStatus Status)
```

#### Parameters

`CenterX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CenterY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`EndX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`EndY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Loops` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`CounterClockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Deviation` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

